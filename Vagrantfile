# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  # ----------------------------------------------------------------------------
  # 1. Càpsula base
  # ----------------------------------------------------------------------------
  config.vm.box = "debian/bookworm64"

  # ----------------------------------------------------------------------------
  # 2. Nom de la màquina (visible a VirtualBox / gestor)
  # ----------------------------------------------------------------------------
  config.vm.provider "virtualbox" do |vb|
    vb.name = "pj9f4a12-mogona"
  end

  # ----------------------------------------------------------------------------
  # 3. Hostname + domini
  # ----------------------------------------------------------------------------
  config.vm.hostname = "pj9f4a12-mogona.clotfje.net"

  # ----------------------------------------------------------------------------
  # 4. Xarxa → bridged → utilitza la WiFi del portàtil
  #     (l'ordinador et preguntarà quin adaptador vols si no especifiques)
  # ----------------------------------------------------------------------------
  config.vm.network "public_network", bridge: [
    "Wi-Fi",                    # macOS / algunes versions Windows
    "Wi-Fi (AirPort)",          # macOS clàssic
    "WLAN",                     # algunes distribucions Linux
    "wlan0",                    # Linux amb nom curt
    "wlp2s0", "wlp3s0",         # noms habituals en Linux modern
    "Intel(R) Wi-Fi",           # Windows habitual
  ], use_dhcp_assigned_default_route: true

  # Alternativa més senzilla (més recomanable la primera vegada):
  # config.vm.network "public_network"   # → et pregunta interactivament

  # Si saps el nom **exacte** de la teva targeta WiFi pots posar-ho fix:
  # config.vm.network "public_network", bridge: "wlp2s0"

  # ----------------------------------------------------------------------------
  # 5. Recursos hardware
  # ----------------------------------------------------------------------------
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus   = 3
  end

  # ----------------------------------------------------------------------------
  # 6. Provisionament: paquets + docker + afegir vagrant al grup docker
  # ----------------------------------------------------------------------------
  config.vm.provision "shell", inline: <<-SHELL
    export DEBIAN_FRONTEND=noninteractive

    # Actualitzem i instal·lem paquets bàsics
    apt-get update -qq
    apt-get install -yq --no-install-recommends \
      net-tools \
      whois \
      curl \
      ca-certificates \
      gnupg \
      lsb-release

    # Afegim repositori oficial de Docker
    curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | \
      tee /etc/apt/sources.list.d/docker.list > /dev/null

    # Instal·lem Docker Engine
    apt-get update -qq
    apt-get install -yq --no-install-recommends \
      docker-ce \
      docker-ce-cli \
      containerd.io \
      docker-compose-plugin

    # Afegim l'usuari vagrant al grup docker (sense necessitat de logout/login)
    usermod -aG docker vagrant

    # Opcional: permetre executar docker sense sudo immediatament en aquesta sessió
    newgrp docker || true

    echo "------------------------------------------------------------"
    echo " Docker instal·lat. Comprova versió:"
    docker --version
    echo " Usuari 'vagrant' ja pertany al grup docker"
    echo "------------------------------------------------------------"
  SHELL

end