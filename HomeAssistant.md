* download etcher
* download image: image_2017-10-11-Hassbian.zip
* Use etcher to flash image to sd-card
* create file named 'ssh' in root of ssd card
  * login to pi
  * change passwd
  * sudo apt-get update
  * sudo apt-get upgrade
  * [Install Samba](Samba)
  * sudo apt-get install samba samba-common-bin
  * update samba configuration
    *
* copy configurations file (*.yaml) to homeassistant directory