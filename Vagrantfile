# -*- mode: ruby -*-
# vi: set ft=ruby :

# VARIABLES
BOX_IMAGE = "debian/bookworm64"
PROVIDER = "virtualbox"
NOM_MAQUINA_VIRTUAL = "pj9f4a12-heibca"
NUM_CPUS = 3
MEMORIA_RAM = 2048
HOSTNAME = "pj9f4a12-heibca.clotfje.net"
CARPETA_MAQ_FIS = "../projectes"
CARPETA_MAQ_VIR = "/home/vagrant/projectes"
TIPUS_DE_XARXA = "Intel(R) Wi-Fi 6 AX200 160MHz"

Vagrant.configure("2") do |config|

  config.vm.box = BOX_IMAGE

  config.vm.provider PROVIDER do |provider|
    provider.name = NOM_MAQUINA_VIRTUAL
    provider.memory = MEMORIA_RAM
    provider.cpus = NUM_CPUS
    provider.customize ['modifyvm', :id, '--clipboard', 'bidirectional']
  end

  config.vm.hostname = HOSTNAME
  config.vm.synced_folder CARPETA_MAQ_FIS, CARPETA_MAQ_VIR, create: true
  config.vm.network "public_network", bridge: TIPUS_DE_XARXA

  config.vm.provision "shell", inline: <<-SHELL
    sudo apt-get -y update
    sudo apt-get -y install net-tools whois aptitude
    sudo apt-get -y install apt-transport-https ca-certificates curl gnupg
    curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker.gpg
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    sudo apt-get -y update
    sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
    sudo gpasswd -a vagrant docker
  SHELL

end