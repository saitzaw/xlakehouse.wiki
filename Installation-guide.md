## Installation 
Using on the WSL but same installation in GNU/Linux   

## Install Ubuntu on WSL 
- `wsl --install` 
- this command will install the default Ubuntu version. 
### Search other flavor 
- `wsl --list --online` 
### Install other GNU/Linux 
- wsl --install -d <distro> 

### Setup user name and password 
- Setup the Linux user name and password 

### Login into a distro 
- default -> `wsl` 
- other distro -> `wsl -d <new distribution name>`

## Update and Upgrade distro 
- DEB -> `sudo apt update && upgrade` 
- RPM -> `sudo yum update && upgrade` 
- RPM(SuSE) -> `sudo zypper update && upgrade` 
- RPM(fedora) -> `sudo dnf update && upgrade`

## Install curl & wget 
- DEB -> `sudo apt install curl wget`
- RPM -> `sudo yum install curl wget`
- RPM(SuSE) -> `sudo zypper install curl wget` 
- RPM(Fedora) -> `sudo dnf install curl wget`

## Install VIM 
- DEB -> `sudo apt install vim`
- RPM -> `sudo yum install vim`
- RPM(SuSE) -> `sudo zypper install vim` 
- RPM(Fedora) -> `sudo dnf install vim`

## Install tree (OPTIONAL)
- DEB -> `sudo apt install tree`
- RPM -> `sudo yum install tree`
- RPM(SuSE) -> `sudo zypper install tree` 
- RPM(Fedora) -> `sudo dnf install tree`

## Install htop (OPTIONAL)
- DEB -> `sudo apt install htop`
- RPM -> `sudo yum install htop`
- RPM(SuSE) -> `sudo zypper install htop` 
- RPM(Fedora) -> `sudo dnf install htop`

## Install Docker 
- Install docker in WSL 
- Install docker desktop in windows 
[Docker for Windows WSL](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers)

## Install Python version manager 
- `curl https://pyenv.run | bash`
[For more detail](https://github.com/pyenv/pyenv?tab=readme-ov-file#installation)

## Install Python package/module manager 
[Poetry URL](https://python-poetry.org/docs/)

## Install DBT 
- Note for DBT don't be use the poetry or other manager 
- `pip install dbt-core dbt-postgres`

## Install Java
- check the system is already installed java or not. `java -version`
- if the system is not installed Java use the 11 or 21 based on the project requirement. `sudo apt-get install openjdk-11-jdk`

## Install sbt 
`sudo apt-get install sbt`

## Install Apache Airflow 
- `pip install apache-airflow` 

## Install Elastic 
- [ElasticSearch](https://www.elastic.co/downloads/elasticsearch)

## Install Kibana 
- [Kibana](https://www.elastic.co/downloads/kibana)

## Install Logstash 
- [Logstash](https://www.elastic.co/downloads/logstash)

