Welcome to the colab-server wiki!

# Setup
## Installing Docker in ubuntu
    sudo apt install docker
    sudo apt install docker-compose
    sudo usermod -aG docker $USER

## Installing Docker in Arch
    pacman -S docker docker-compose
    usermod -aG docker $USER
    systemctl enable docker
    systemctl start docker