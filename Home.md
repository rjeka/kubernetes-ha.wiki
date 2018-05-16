Здравствуйте!

В данной публикации я хотел бы рассказать  о кластере  Kubernetes с высокой доступностью (HA) .

<img src="https://www.newicon.net/wp-content/uploads/2017/11/Kubernetes.png?x38130" alt="image"/>

Оглавление:

<ol>
	<li> <a href="#introduction">Вступление</a></li> 
        <li> <a href="#po">Список используемого софта </a></li> 
        <li> <a href="#hostslist">Список и назначение хостов </a></li> 
        <li> <a href="#deployshema">Принцип работы и развертывания</a></li>
        <li> <a href="#beforebegin">Подготовка ОС к развертыванию. Установка docker, kubeadm, kubelet и kubectl </a></li> 
        <li> <a href="#startscript">Подготовка конфигурационного скрипта</a></li> 
        <li> <a href="#etcd"> Создание etcd кластера</a></li> 
        <li> <a href="#firstmaster">Инициализация мастера с помощью kubeadm</a></li> 
        <li> <a href="#cidr">Настройка CIDR </a></li> 
        <li> <a href="#othermaster">Инициализация остальных мастернод</a></li> 
        <li> <a href="#balancer">Настройка keepalived и виртуального IP</a></li> 
        <li> <a href="#worknode">Добавление рабочих нод в кластер </a></li>    
        <li> Дополнительно 
               <ul>
  	                  <li> <a href="#dashboard">Dashboard </a></li>
                          <li> <a href="#heapster">Heapster </a></li>
              </ul>
       </li>    
</ol><cut />
<anchor>introduction</anchor><strong>Вступление</strong>

На новом месте работы пришлось столкнуться с интересной задачей, а именно: развернуть высокодоступный  kubernetes  кластер. Основной посыл задачи был добиться максимальной отказоустойчивости работы кластера при выходе из строя физических машин.

Небольшое вступление:

В работу мне достался проект с минимальным количеством документации и одним развернутым стендом, на котором в docker контейнерах "болтались" отдельные компоненты данного проекта. Так же на этом стенде работали четыре фронта для разных служб, запущенные через pm2.   

После того, как я смог разобраться со схемой сервисов и логикой их работы, дело осталось за выбором инфраструктуры, на которой проект будет работать.  После всех обсуждений остановились на  двух вариантах развития событий. Первый - все запихать в lxc контейнеры и рулить всем с помощью ansible. Второй - оставить все в докере и попробовать в работе k8s 
По первому варианту работает большинство проектов в нашей компании. Однако, в данном случае, мы все же решили оставить все в docker, но поместить проект в отказоустойчивый кластер при помощи kubernetes. 

Для повышенной отказоустойчивости  кластер было решено разворачивать с пятью мастер нодами.

Согласно таблице в документации etcd на <a href="https://coreos.com/etcd/docs/latest/v2/admin_guide.html">сайте CoreOS</a>, 

<img src="https://habrastorage.org/webt/pi/22/lc/pi22lczm4hcv7vjz_bld6yesydg.png" />

рекомендуется иметь нечетное число членов в кластере. Для того, чтобы кластер продолжал работать после выхода из строя одного члена (в нашем случае мастера kubernetes), нужно минимум 3 машины. Для того что бы кластер работал после потери 2 машин, их нужно иметь 5. Мы решили перестраховаться и развернуть вариант с 5 мастерами. 

У kubernetes очень подробная официальная документация, хотя, на мой взгляд, достаточно запутанная; особенно, когда сталкиваешься с этим продуктом в первый раз. 

Плохо, что в документах в основном описываются схемы работы, когда в кластере присутствует только одна нода с ролью master. В интернете также не очень много информации по работе кластера в режиме HA , а  в русскоязычной его части, по моему, нет вообще. Поэтому я решил поделится своим опытом. Возможно, он кому -то пригодится. Итак, начну:
<anchor>deployshema</anchor>
Основная идея была подсмотрена на <a href="https://github.com/cookeem/kubeadm-ha">githab у cookeem </a>. В общем-то я ее и реализовал, исправив большинство недочетов в конфигах,  увеличив количество мастер нод в кластере до пяти. Все нижеприведенные конфиги и скрипты можно скачать с <a href="https://github.com/rjeka/kubernetes-ha">моего репозитория на GitHub</a>.

<h4>Краткая схема и описание архитектуры развертывания</h4><img src="https://habrastorage.org/webt/qo/mi/un/qomiunfreqwd2oyor5h-hjrjzm8.png" />

Вся суть схемы заключается в следующем: 

<ul>
	<li>создаем etcd кластер </li>
        <li>при помощи kubeadm init создаем первого мастера сертификаты, ключи и.т.д. </li>
        <li>с помощью сгенерированых файлов конфигурации инициализируем остальные 4 мастер ноды
 </li>
        <li>конфигурируем балансировщик nginx на каждой мастер ноде для виртуального адреса </li>
        <li>меняем адрес и порт API сервера на выделенный виртуальный адрес </li>
        <li>Добавляем в кластер рабочие ноды </li>
</ul>
 <anchor>po</anchor>
<strong>Список используемого софта</strong>
<ul> <li> linux:
Выбор операционной системы. Изначально хотели попробовать в работе CoreOS, но именно в момент нашего выбора компания, выпускавшая данную ОС, была приобретена RedHat. После приобретения CoreOS, RedHat не объявила свои дальнейшие планы на приобретенные разработки, поэтому мы побоялись использовать ее, в связи с возможными лицензионными ограничениями в будущем. 

Я выбрал Debian 9.3 (Stretch) просто потому что больше привык с ней работать; в общем -то особой разницы в выборе ОС для Kubernetes нет. Вся нижеприведенная схема будет работать на любой поддерживаемой ОС, из  <a href="https://kubernetes.io/docs/setup/independent/install-kubeadm/">списка в официальной документации к kubernetes</a> 

   <ul>
	<li>Debian </li>
        <li>Ubuntu </li>
        <li>HypriotOS </li>
        <li>CentOS</li>
        <li>RHEL</li>
        <li>Fedora </li>
        <li>Container Linux</li>
   </ul></li>
<li>контейнеры:

На момент написания статьи docker version 17.03.2-ce, build f5ec1e2 и docker-compose version 1.8.0, рекомендованная документацией.</li>
<li>Kubernetes v1.9.3</li>
<li>networks add-ons: flannel</li>
<li> Балансировщик: nginx

Виртуальный IP: keepalived Version: 1:1.3.2-1</li></ul>
<anchor>hostslist</anchor>
<h4>Список хостов</h4>
<table>
  <tr>
    <th><b>Имена хостов</b></th>
    <th><b>IP адрес</b></th>
     <th><b>Описание</b></th> 
               <th><b>Компоненты</b></th>
  </tr>
  <tr>
    <td>hb-master01 ~ 03</td>
    <td>172.26.133.21 ~ 25 </td>
    <td>master nodes * 5</td>
              <td>keepalived, nginx, etcd, kubelet, kube-apiserver, kube-scheduler, kube-proxy, kube-dashboard, heapster</td>
  </tr>
  <tr> 
    <td>N\A</td>
    <td>172.26.133.20</td>
    <td>keepalived virtual IP</td>
              <td>N\A</td> 
  </tr>
       <tr> 
    <td>hb-node01 ~ 03</td>
    <td>172.26.133.26 ~ 28</td>
    <td>Рабочие ноды * 3</td>
              <td>kubelet, kube-proxy</td> 
  </tr>
</table>
<anchor>beforebegin</anchor>
<h4>Подготовка ОС к развертыванию. Установка docker, kubeadm, kubelet и kubectl</h4>
Прежде чем начать развертывание, на всех нодах кластера нужно подготовить систему, а именно: установить нужные пакеты, настроить фаервол, отключить swap  Как говорится, before you begin. 

<source lang="bash">$ sudo -i
:~#</source>
Если используется swap, то его нужно отключить; kubeadm не поддерживает работу со swap. Я сразу ставил систему без раздела swap. 

<source lang="bash">swapoff -a</source>
Правим /etc/fstab . Либо в ручную

<source lang="bash">vim /etc/fstab

# swap was on /dev/sda6 during installation
#UUID=5eb7202b-68e2-4bab-8cd1-767dc5a2ee9d none  swap  sw    0   0</source>
Лиибо через sed

<source lang="bash">sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab</source>
В Debian 9 нет selinux. Если в вашем дистрибутиве он есть, то его нужно перевести в permissive mode

Если в iptables есть какие либо правила, то их желательно очистить. Во время установки и настройки, Docker и kubernetes пропишут свои правила фаервола. 

На каждой ноде кластера обязательно указать правильный hostname. 

<source lang="bash">vim /etc/hostname
hb-master01
</source>
На этом подготовка закончена, выполним перезагрузку перед следующим шагом

<source lang="bash">reboot</source>
На какждой машине кластера устанавливаем docker по инструкции из <a href="https://kubernetes.io/docs/setup/independent/install-kubeadm/">документации kubernetes</a>:

<source lang="bash">apt-get update
apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common \
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
add-apt-repository \
   "deb https://download.docker.com/linux/$(. /etc/os-release; echo "$ID") \
   $(lsb_release -cs) \
   stable"
apt-get update && apt-get install -y docker-ce=$(apt-cache madison docker-ce | grep 17.03 | head -1 | awk '{print $3}')  docker-compose</source>
Далее ставим kubeadm, kubelet и kubectl по той же инструкции.

<source lang="bash">apt-get update && apt-get install -y apt-transport-https
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
apt-get update
apt-get install -y kubelet kubeadm kubectl</source>
Устанавливаем keepalived:

<source lang="bash">apt-get install keepalived
systemctl enable keepalived && systemctl restart keepalived</source>
Для корректной работы CNI (Container Network Interface) нужно установить /proc/sys/net/bridge/bridge-nf-call-iptables в значение 1

<source lang="bash">sysctl net.bridge.bridge-nf-call-iptables=1</source>
<anchor>startscript</anchor>
<h4>Подготовка конфигурационного скрипта</h4>
<source lang="bash">git clone https://github.com/rjeka/kubernetes-ha.git
cd kubernetes-ha</source>
На каждой мастер ноде подготавливаем скрипт create-config.sh

<source lang="bash">vim create-config.sh

#!/bin/bash

# local machine ip address
export K8SHA_IPLOCAL=172.26.133.21

# local machine etcd name, options: etcd1, etcd2, etcd3, etcd4, etcd5
export K8SHA_ETCDNAME=etcd1

# local machine keepalived state config, options: MASTER, BACKUP. One keepalived cluster only one MASTER, other's are BACKUP
export K8SHA_KA_STATE=MASTER

# local machine keepalived priority config, options: 102, 101, 100, 99, 98. MASTER must 102
export K8SHA_KA_PRIO=102

# local machine keepalived network interface name config, for example: eth0
export K8SHA_KA_INTF=ens18

#######################################
# all masters settings below must be same
#######################################

# master keepalived virtual ip address
export K8SHA_IPVIRTUAL=172.26.133.20

# master01 ip address
export K8SHA_IP1=172.26.133.21

# master02 ip address
export K8SHA_IP2=172.26.133.22

# master03 ip address
export K8SHA_IP3=172.26.133.23

# master04 ip address
export K8SHA_IP4=172.26.133.24

# master05 ip address
export K8SHA_IP5=172.26.133.25

# master01 hostname
export K8SHA_HOSTNAME1=hb-master01

# master02 hostname
export K8SHA_HOSTNAME2=hb-master02

# master03 hostname
export K8SHA_HOSTNAME3=hb-master03

# master04 hostname
export K8SHA_HOSTNAME4=hb-master04

# master04 hostname
export K8SHA_HOSTNAME4=hb-master05

# keepalived auth_pass config, all masters must be same
export K8SHA_KA_AUTH=55df7dc334c90194d1600c483e10acfr

# kubernetes cluster token, you can use 'kubeadm token generate' to get a new one
export K8SHA_TOKEN=4ae6cb.9dbc7b3600a3de89

# kubernetes CIDR pod subnet, if CIDR pod subnet is "10.244.0.0/16" please set to "10.244.0.0\\/16"
export K8SHA_CIDR=10.244.0.0\\/16

##############################
# please do not modify anything below
##############################
</source>
В самом файле конфигурации у cookeem оставлены достаточно подробные комментарии, но все же давайте пробежимся по основным пунктам:

<spoiler title="Расшифровка create-config.sh ">
# настройки на локальной машине каждой из нод (на каждой ноде свои)
<b>K8SHA_IPLOCAL</b> - IP адрес ноды на которой настраивается скрипт
<b>K8SHA_ETCDNAME</b> - имя локальной машины в кластере ETCD, соответственно на master01 - etcd1, master02 - etcd2 и т.д.<cut />
<b>K8SHA_KA_STATE</b> - роль в keepalived. Одна нода MASTER, все остальные BACKUP. 
<b>K8SHA_KA_PRIO</b> - приоритет keepalived, у мастера 102 у остальных 101, 100, .....98. При падении мастера с номером 102, его место занимает нода с номером 101 и так далее.
<b>K8SHA_KA_INTF</b> - keepalived network interface. Имя интерфейса который будет слушать keepalived

# общие настройки для всех мастернод одинаковые
<b>K8SHA_IPVIRTUAL</b>=172.26.133.20 - виртуальный IP кластера. 
<b>K8SHA_IP1...K8SHA_IP5 - IP</b> адреса мастеров
<b>K8SHA_HOSTNAME1 ...K8SHA_HOSTNAME5 </b>- имена хостов для мастернод. Важный пункт, по этим именам kubeadm будет генерировать сертификаты. 
<b>K8SHA_KA_AUTH</b> - пароль для keepalived. Можно задать произвольный
<b>K8SHA_TOKEN</b> - токен кластера. Можно сгенерировать командой <b>kubeadm token generate</b>
<b>K8SHA_CIDR</b> - адрес подсети для подов. Я использую flannel поэтому CIDR 0.244.0.0/16. Обязательно экранировать - в конфиге должно быть K8SHA_CIDR=10.244.0.0\\/16
 </spoiler>
После того, как все значения прописаны, на каждой мастерноде требуется запустить скрипт create-config.sh для создания конфигов 

<source lang="bash">kubernetes-ha# ./create-config.sh</source>
<anchor>etcd</anchor>
<h4>Создание etcd кластера</h4>
На основании полученных конфигов создаем etcd кластер

<source lang="bash">docker-compose --file etcd/docker-compose.yaml up -d
</source>
После того, как на всех мастерах поднялись контейнеры, проверяем статус etcd

<source lang="bash">docker exec -ti etcd etcdctl cluster-health

member 3357c0f051a52e4a is healthy: got healthy result from http://172.26.133.24:2379
member 4f9d89f3d0f7047f is healthy: got healthy result from http://172.26.133.21:2379
member 8870062c9957931b is healthy: got healthy result from http://172.26.133.23:2379
member c8923ecd7d317ed4 is healthy: got healthy result from http://172.26.133.22:2379
member cd879d96247aef7e is healthy: got healthy result from http://172.26.133.25:2379
cluster is healthy
</source>
<source lang="bash">docker exec -ti etcd etcdctl member list

3357c0f051a52e4a: name=etcd4 peerURLs=http://172.26.133.24:2380 clientURLs=http://172.26.133.24:2379,http://172.26.133.24:4001 isLeader=false
4f9d89f3d0f7047f: name=etcd1 peerURLs=http://172.26.133.21:2380 clientURLs=http://172.26.133.21:2379,http://172.26.133.21:4001 isLeader=false
8870062c9957931b: name=etcd3 peerURLs=http://172.26.133.23:2380 clientURLs=http://172.26.133.23:2379,http://172.26.133.23:4001 isLeader=false
c8923ecd7d317ed4: name=etcd2 peerURLs=http://172.26.133.22:2380 clientURLs=http://172.26.133.22:2379,http://172.26.133.22:4001 isLeader=true
cd879d96247aef7e: name=etcd5 peerURLs=http://172.26.133.25:2380 clientURLs=http://172.26.133.25:2379,http://172.26.133.25:4001 isLeader=false</source>
Если с кластером, все в порядке, то двигаемся дальше. Если что -то не так, то смотрим логи

<source lang="bash">docker logs etcd</source>
<anchor>firstmaster</anchor>
<h4>Инициализация первой мастер ноды с помощью kubeadm</h4>
На hb-master01 используя kubeadm выполняем инициализацию кластера kubernetes.

<source lang="bash">kubeadm init --config=kubeadm-init.yaml</source>
Если будет ошибка по версии Kubelet то к строке нужно добавить ключ

<source lang="bash">--ignore-preflight-errors=KubeletVersion</source>
После того как мастер инициализируется, kubeadm выведет на экран служебную информацию. В ней будет указан token и хэш для инициализации других членов кластера. Обязательно сохраните строчку вида: <b>kubeadm join --token XXXXXXXXXXXX 172.26.133.21:6443 --discovery-token-ca-cert-hash sha256:XXXXXXXXXXXXXXXXXXXXXXX</b>, где нибудь отдельно, так как данная информация выводится один раз; если токены будут утеряны, их придется генерировать заново. 

<source lang="bash">Your Kubernetes master has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

You can now join any number of machines by running the following on each node
as root:

 kubeadm join --token XXXXXXXXXXXX 172.26.133.21:6443 --discovery-token-ca-cert-hash sha256:XXXXXXXXXXXXXXXXXXXXXXX
</source>
Далее нужно установить переменную окружения, для возможности работать с кластером от root

<source lang="bash">vim ~/.bashrc
export KUBECONFIG=/etc/kubernetes/admin.conf</source>
<source lang="bash">source ~/.bashrc</source>
Если нужно работать под обычным пользователем, то следуем инструкции, которая появилась на экране при инициализации мастера. 

<source lang="bash">To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
</source>
Проверяем, что все сделали правильно:

<source lang="bash">kubectl get node
NAME          STATUS     ROLES     AGE       VERSION
hb-master01   NotReady   master    22m       v1.9.5

Мастер будет находится в статусе  NotReady  до того как мы не поднимем сеть cidr, это нормально.

</source>
<anchor>cidr</anchor>
<h4>Настройка CIDR</h4>
<source lang="bash">kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/v0.9.1/Documentation/kube-flannel.yml
clusterrole "flannel" created
clusterrolebinding "flannel" created
serviceaccount "flannel" created
configmap "kube-flannel-cfg" created
daemonset "kube-flannel-ds" created</source>
Проверяем, что все ОК

<source lang="bash">kubectl get pods --all-namespaces
NAMESPACE     NAME                                  READY     STATUS    RESTARTS   AGE
kube-system   kube-apiserver-hb-master01            1/1       Running   0          1h
kube-system   kube-controller-manager-hb-master01   1/1       Running   0          1h
kube-system   kube-dns-6f4fd4bdf-jdhdk              3/3       Running   0          1h
kube-system   kube-flannel-ds-hczw4                 1/1       Running   0          1m
kube-system   kube-proxy-f88rm                      1/1       Running   0          1h
kube-system   kube-scheduler-hb-master01            1/1       Running   0          1h </source>
<anchor>othermaster</anchor>
<h4>Инициализация остальных мастернод</h4>
Теперь после того, как наш кластер работает с одной нодой, настало время ввести в кластер оставшиеся мастерноды. 

Для этого с hb-master01 нужно скопировать каталог /etc/kubernetes/pki в удаленный каталог /etc/kubernetes/  каждого мастера. Для копирования в настройках ssh я временно разрешил подключение руту. После копирования файлов, естественно, данную возможность отключил. 

На каждой из оставшихся мастернод настраиваем ssh сервер

<source lang="bash">vim /etc/ssh/sshd_config
PermitRootLogin yes

systemctl restart ssh
</source>
Копируем файлы

<source lang="bash">scp -r /etc/kubernetes/pki 172.26.133.22:/etc/kubernetes/ \
&& scp -r /etc/kubernetes/pki 172.26.133.23:/etc/kubernetes/ \
&& scp -r /etc/kubernetes/pki 172.26.133.24:/etc/kubernetes/ \
&& scp -r /etc/kubernetes/pki 172.26.133.25:/etc/kubernetes/ 
</source>
Теперь на hb-master02  используйте kubeadm для запуска кластера, убедитесь, что pod kube-apiserver- находится в рабочем состоянии. 

<source lang="bash">kubeadm init --config=kubeadm-init.yaml
Your Kubernetes master has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

You can now join any number of machines by running the following on each node
as root:

  kubeadm join --token xxxxxxxxxxxxxx 172.26.133.22:6443 --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxxxxxxxxxxxxx
</source>
Повторяем на hb-master03, hb-master04, hb-master05

Проверяем, что все мастера инициализировались и работают в кластере

<source lang="bash">kubectl get nodes
NAME          STATUS    ROLES     AGE       VERSION
hb-master01   Ready     master    37m       v1.9.5
hb-master02   Ready     master    33s       v1.9.5
hb-master03   Ready     master    3m        v1.9.5
hb-master04   Ready     master    17m       v1.9.5
hb-master05   Ready     master    19m       v1.9.5
</source>
<source lang="bash">kubectl get pods --all-namespaces
NAMESPACE     NAME                                  READY     STATUS    RESTARTS   AGE
kube-system   kube-apiserver-hb-master01            1/1       Running   0          6m
kube-system   kube-apiserver-hb-master02            1/1       Running   0          1m
kube-system   kube-apiserver-hb-master03            1/1       Running   0          1m
kube-system   kube-apiserver-hb-master04            1/1       Running   0          1m
kube-system   kube-apiserver-hb-master05            1/1       Running   0          10s
kube-system   kube-controller-manager-hb-master01   1/1       Running   0          6m
kube-system   kube-controller-manager-hb-master02   1/1       Running   0          1m
kube-system   kube-controller-manager-hb-master03   1/1       Running   0          1m
kube-system   kube-controller-manager-hb-master04   1/1       Running   0          1m
kube-system   kube-controller-manager-hb-master05   1/1       Running   0          9s
kube-system   kube-dns-6f4fd4bdf-bnxl8              3/3       Running   0          7m
kube-system   kube-flannel-ds-j698p                 1/1       Running   0          6m
kube-system   kube-flannel-ds-mf9zc                 1/1       Running   0          2m
kube-system   kube-flannel-ds-n5vbm                 1/1       Running   0          2m
kube-system   kube-flannel-ds-q7ztg                 1/1       Running   0          1m
kube-system   kube-flannel-ds-rrrcq                 1/1       Running   0          2m
kube-system   kube-proxy-796zl                      1/1       Running   0          1m
kube-system   kube-proxy-dz25s                      1/1       Running   0          7m
kube-system   kube-proxy-hmrw5                      1/1       Running   0          2m
kube-system   kube-proxy-kfjst                      1/1       Running   0          2m
kube-system   kube-proxy-tpkbt                      1/1       Running   0          2m
kube-system   kube-scheduler-hb-master01            1/1       Running   0          6m
kube-system   kube-scheduler-hb-master02            1/1       Running   0          1m
kube-system   kube-scheduler-hb-master03            1/1       Running   0          1m
kube-system   kube-scheduler-hb-master04            1/1       Running   0          48s
kube-system   kube-scheduler-hb-master05            1/1       Running   0          29s
</source>
Создадим реплики службы kube-dns. На hb-master01 выполнить

<source lang="bash">kubectl scale --replicas=5 -n kube-system deployment/kube-dns</source>
На всех мастернодах в файл конфигурации внести строчку с количеством api серверов 

<source lang="bash">vim /etc/kubernetes/manifests/kube-apiserver.yaml
- --apiserver-count=5 

systemctl restart docker && systemctl restart kubelet
</source>
<anchor>balancer</anchor>
<h4>Настройка keepalived и виртуального IP</h4>
На всех мастернодах настраиваем keepalived и nginx в качестве балансировщика 

<source lang="bash">systemctl restart keepalived
docker-compose -f nginx-lb/docker-compose.yaml up -d
</source>
Тестируем работу

<source lang="bash">curl -k https://172.26.133.21:16443 | wc -1
wc: invalid option -- '1'
Try 'wc --help' for more information.
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   233  100   233    0     0  15281      0 --:--:-- --:--:-- --:--:-- 15533
</source>
Если 100 % - то все ОК. 

После того, как мы получили работающий виртуальный адрес, укажем его как адрес API сервера.

На hb-master01 

<source lang="bash">kubectl edit -n kube-system configmap/kube-proxy
server: https://172.26.133.20:16443
</source>
Удалим все kube-proxy pod для их рестарта с новыми параметрами.

<source lang="bash">kubectl get pods --all-namespaces -o wide | grep proxy
kubectl delete pod -n kube-system kube-proxy-XXX
</source>
Проверим, что все рестартанули

<source lang="bash">kubectl get pods --all-namespaces -o wide | grep proxy
kube-system   kube-proxy-2q7pz                      1/1       Running   0          28s       172.26.133.22   hb-master02
kube-system   kube-proxy-76vnw                      1/1       Running   0          10s       172.26.133.23   hb-master03
kube-system   kube-proxy-nq47m                      1/1       Running   0          19s       172.26.133.24   hb-master04
kube-system   kube-proxy-pqqdh                      1/1       Running   0          35s       172.26.133.21   hb-master01
kube-system   kube-proxy-vldg8                      1/1       Running   0          32s       172.26.133.25   hb-master05
</source>
<anchor>worknode</anchor>
<h4>Добавление рабочих нод в кластер </h4>
На каждой рабочей ноде устанавливаем docke, kubernetes и kubeadm, по аналогии с мастерами.
Добавляем ноду в кластер, используя токены сгенерированные при инициализации hb-master01

<source lang="bash">kubeadm join --token xxxxxxxxxxxxxxx 172.26.133.21:6443 --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
[preflight] Running pre-flight checks.
	[WARNING FileExisting-crictl]: crictl not found in system path
[discovery] Trying to connect to API Server "172.26.133.21:6443"
[discovery] Created cluster-info discovery client, requesting info from "https://172.26.133.21:6443"
[discovery] Requesting info from "https://172.26.133.21:6443" again to validate TLS against the pinned public key
[discovery] Cluster info signature and contents are valid and TLS certificate validates against pinned roots, will use API Server "172.26.133.21:6443"
[discovery] Successfully established connection with API Server "172.26.133.21:6443"

This node has joined the cluster:
* Certificate signing request was sent to master and a response
  was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the master to see this node join the cluster.
</source>
Проверяем, что все рабочие ноды вошли в кластер и они доступны. 

<source lang="bash">kubectl get nodes
NAME          STATUS    ROLES     AGE       VERSION
hb-master01   Ready     master    20h       v1.9.5
hb-master02   Ready     master    20h       v1.9.5
hb-master03   Ready     master    20h       v1.9.5
hb-master04   Ready     master    20h       v1.9.5
hb-master05   Ready     master    20h       v1.9.5
hb-node01     Ready     <none>    12m       v1.9.5
hb-node02     Ready     <none>    4m        v1.9.5
hb-node03     Ready     <none>    31s       v1.9.5
</source>
<b>Только на рабочих нодах</b>  в файлах /etc/kubernetes/bootstrap-kubelet.conf и /etc/kubernetes/kubelet.conf  меняем
значение переменной server на наш виртуальный IP

<source lang="bash">
vim /etc/kubernetes/bootstrap-kubelet.conf
server: https://172.26.133.20:16443
</source>
<source lang="bash">
vim /etc/kubernetes/kubelet.conf 
server: https://172.26.133.20:16443
</source>
<source lang="bash">systemctl restart docker kubelet</source>
На этом шаге настройка кластера закончена. Если вы все сделали правильно, то должны получить отказоустойчивый, рабочий кластер Kubernetes.

Далее Вы можете добавлять новые рабочие ноды по мере надобности. 

Спасибо за внимание, буду рад комментариям, или указаниям на неточности. Также можно создавать issue на github, я постараюсь оперативно реагировать на них. 

С уважением,
Евгений Родионов
<anchor>dashboard</anchor>
<h4>Дополнительно</h4>|
<b>Установка панели управления Kubernetes Dashboard</b>
У Kubernetes кроме cli, имеется не плохая панель инструментов. Устанавливается она очень просто, инструкция и документация есть на <a href="https://github.com/kubernetes/dashboard">GitHub</a>

Команды можно выполнять на любом из 5 мастеров. Я работаю с hb-master01

<source lang="bash">kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml</source>
Проверяем:

<source lang="bash">kubectl get pods --all-namespaces -o wide | grep  kubernetes-dashboard
kube-system   kubernetes-dashboard-5bd6f767c7-cz55w   1/1       Running   0          1m        10.244.7.2      hb-node03
</source>
Панель теперь доступна по адресу:
<blockquote><a href="http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/">http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/</a></blockquote> Но чтобы на нее попасть, нужно пробрасывать proxy c локальной машины с помощью команды

<source lang="bash">kubectl proxy</source>
Мне это не удобно, поэтому я использую <a href="https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport">NodePort </a>и размещу панель по адресу<a href="https://172.26.133.20:30000"> https://172.26.133.20:30000 </a>на первый доступный порт из диапазона, выделенного для NodePort. 

<source lang="bash">kubectl -n kube-system edit service kubernetes-dashboard</source>
Заменяем значение type: ClusterIP на type: NodePort и в секцию port: добавляем значение nodePort: 30000

<img src="https://habrastorage.org/webt/fn/ql/kr/fnqlkren3ltk88xzi8fqwi4vbxa.png" />

Далее создадим пользователя с именем admin-user и полномочиями администратора кластера.

<source lang="bash">kubectl apply -f kube-dashboard/dashboard-adminUser.yaml 
serviceaccount "admin-user" created
clusterrolebinding "admin-user" created
</source>
Получаем токен для пользователя admin-user

<source lang="bash">kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')
Name:         admin-user-token-p8cxl
Namespace:    kube-system
Labels:       <none>
Annotations:  kubernetes.io/service-account.name=admin-user
              kubernetes.io/service-account.uid=0819c99c-2cf0-11e8-a281-a64625c137fc

Type:  kubernetes.io/service-account-token

Data
====
ca.crt:     1025 bytes
namespace:  11 bytes
token: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
</source>
Копируем token и переходим по адресу:
<blockquote><a href="https://172.26.133.20:30000/">https://172.26.133.20:30000/</a></blockquote> Теперь нам доступна панель управления Kubernetes кластера c полномочиями админа. 

<img src="https://habrastorage.org/webt/ry/sk/jh/ryskjhvlqcb_k_jmugsjjk8xs0u.png" />
<anchor>heapster</anchor>
<h4>Heapster</h4>
Далее установим Heapster. Это инструмент для мониторинга ресурсов всех составляющих кластера.  <a href="https://github.com/kubernetes/heapster"> Страничка проекта на GitHub</a> 

Установка:

<source lang="bash">git clone https://github.com/kubernetes/heapster.git
cd heapster
kubectl create -f deploy/kube-config/influxdb/
deployment "monitoring-grafana" created
service "monitoring-grafana" created
serviceaccount "heapster" created
deployment "heapster" created
service "heapster" created
deployment "monitoring-influxdb" created
service "monitoring-influxdb" created
</source>
<source lang="bash">
kubectl create -f deploy/kube-config/rbac/heapster-rbac.yaml
clusterrolebinding "heapster" created
</source>
Через пару минут должна пойти информация. Проверяем:

<source lang="bash">kubectl top nodes
NAME          CPU(cores)   CPU%      MEMORY(bytes)   MEMORY%   
hb-master01   166m         4%        1216Mi          31%       
hb-master02   135m         3%        1130Mi          29%       
hb-master03   142m         3%        1091Mi          28%       
hb-master04   193m         4%        1149Mi          29%       
hb-master05   144m         3%        1056Mi          27%       
hb-node01     41m          1%        518Mi           3%        
hb-node02     38m          0%        444Mi           2%        
hb-node03     45m          1%        478Mi           2%    </source>
Также метрики доступны в web интерфейсе

<img src="https://habrastorage.org/webt/lj/v7/bi/ljv7bithp-t13ga2oj0p6br7upu.png" />

Спасибо за внимание. 

<b>Использование материалы:</b>

<ul>
        <li> <a href="https://github.com/cookeem/kubeadm-ha">kubeadm-highavailiability - kubernetes high availiability deployment based on kubeadm, for Kubernetes version 1.9.x/1.7.x/1.6.x</a></li>
        <li><a href="https://kubernetes.io/docs/home/?path=users&persona=app- developer&level=foundational">Kubernetes Documentation</a> </li>
        <li><a href="https://habrahabr.ru/post/258443/">Основы Kubernetes</a> </li>
        <li> <a href="http://alesnosek.com/blog/2017/02/14/accessing-kubernetes-pods-from-outside-of-the-cluster/">Accessing Kubernetes Pods from Outside of the Cluster</a></li>
</ul>