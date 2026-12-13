IMAGE = "bento/ubuntu-22.04"
IMAGE_VERSION = "202510.26.0"
CLUSTER_CONFIG = {
  "control1" => { :ip => "192.168.56.10", :cpus => 2, :mem => 2048 },
  "worker1" => { :ip => "192.168.56.11", :cpus => 1, :mem => 2048 },
  "worker2" => { :ip => "192.168.56.12", :cpus => 2, :mem => 4096 }
}

# method to setup containerd and kubernetes tools (kubeadm, kubelet, kubectl, kubernetes-cni)
def provision_cri_and_provision_kubernetes_tools(vm)
  vm.vm.provision "shell", inline: <<-'SCRIPT'
    echo "Configuring Linux Kernel Settings..."
    sudo cp /vagrant/files/99-kubernetes-cri.conf \
        /etc/sysctl.d/99-kubernetes-cri.conf
    sudo sysctl --system

    echo "Refreshing system's local database of available software..."
    sudo apt update
    
    echo "Installing jq..."
    sudo apt-get install -y jq
    
    mkdir -p /home/vagrant/github
    
    echo "Pulling the cka GitHub repository..."
    git clone https://github.com/sandervanvugt/cka.git /home/vagrant/github/cka
    
    echo "Installing the CRI..."
    sudo /home/vagrant/github/cka/setup-container.sh
    
    echo "Installing the tools of the PREVIOUS version of Kubernetes (kubeadm, kubelet, kubectl, kubernetes-cni)..."
    sudo /home/vagrant/github/cka/setup-kubetools-previousversion.sh
  SCRIPT
end

def install_cri_tools(vm)
  vm.vm.provision "shell", inline: <<-'SCRIPT'
    echo "Installing cri-tools for crictl..."
    sudo apt install -y cri-tools

    sudo cp /home/vagrant/github/cka/crictl.yaml /etc/crictl.yaml
  SCRIPT
end

def install_etcdctl_and_etcdutl(vm, vm_name)
  vm.vm.provision "shell", inline: <<-SCRIPT
    echo "Installing etcdctl and etcdutl on #{vm_name}..."
    ETCD_VER=v3.6.17

    curl -L https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz \
      -o etcd.tar.gz

    mkdir -p $HOME/etcd-download

    tar -xzf etcd.tar.gz \
      -C $HOME/etcd-download \
      --strip-components=1

    sudo install -m 0755 $HOME/etcd-download/etcdctl /usr/local/bin/etcdctl
    sudo install -m 0755 $HOME/etcd-download/etcdutl /usr/local/bin/etcdutl

    echo "Installed versions:"
    etcdctl version
    etcdutl version
  SCRIPT
end

Vagrant.configure("2") do |config|
  # Common configuration
  CLUSTER_CONFIG.each do |name, properties|
    config.vm.define name do |node|
      node.vm.box = IMAGE
      node.vm.box_version = IMAGE_VERSION
      node.vm.hostname= name

      # Assign static IP address to each VM
      node.vm.network "private_network", ip: properties[:ip]

      # Hardware resource allocation
      node.vm.provider "virtualbox" do |vb|
        vb.memory = properties[:mem]
        vb.cpus = properties[:cpus]
      end

      # Install CRI and K8s tools on each node
      provision_cri_and_provision_kubernetes_tools(node)
      install_cri_tools(node)

      # Installing etcdctl and etcdutl only on a control node
      if name == "control1"
        install_etcdctl_and_etcdutl(node, name)
      end
    end
  end

end
