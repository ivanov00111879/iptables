Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu-26"
  config.vm.boot_timeout = 600

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "512"
    vb.cpus = 1
  end

  # 1. inetRouter: основной шлюз в интернет + Port Knocking
  config.vm.define "inetRouter" do |box|
    box.vm.hostname = "inetRouter"
    box.vm.network "private_network", ip: "192.168.255.1", virtualbox__intnet: "net_inet_central"
  end

  # 2. inetRouter2: второй роутер, доступный с хоста по порту 8080
  config.vm.define "inetRouter2" do |box|
    box.vm.hostname = "inetRouter2"
    box.vm.network "forwarded_port", guest: 8080, host: 8080, id: "nginx_fwd"
    box.vm.network "private_network", ip: "192.168.255.2", virtualbox__intnet: "net_inet_central"
  end

  # 3. centralRouter: маршрутизатор внутренней сети, делает knock на inetRouter
  config.vm.define "centralRouter" do |box|
    box.vm.hostname = "centralRouter"
    box.vm.network "private_network", ip: "192.168.255.3", virtualbox__intnet: "net_inet_central"
    box.vm.network "private_network", ip: "192.168.0.1", virtualbox__intnet: "net_central_lan"
  end

  # 4. centralServer: веб-сервер с Nginx во внутренней сети
  config.vm.define "centralServer" do |box|
    box.vm.hostname = "centralServer"
    box.vm.network "private_network", ip: "192.168.0.2", virtualbox__intnet: "net_central_lan"
  end

  # Запуск Ansible после поднятия всех машин
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "ansible/playbook.yml"
    ansible.groups = {
      "routers" => ["inetRouter", "inetRouter2", "centralRouter"],
      "servers" => ["centralServer"]
    }
  end
end
