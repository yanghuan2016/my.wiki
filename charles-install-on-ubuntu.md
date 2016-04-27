* Install on ubuntu

`
sudo wget -q -O - https://www.charlesproxy.com/packages/apt/PublicKey | sudo apt-key add -
sudo sh -c 'echo deb https://www.charlesproxy.com/packages/apt/ charles-proxy main > /etc/apt/sources.list.d/charles.list'
sudo apt-get update
sudo apt-get install charles-proxy
`

* Hacking

`
sudo curl -Lv "https://github.com/100apps/charles-hacking/blob/master/charles.jar?raw=true" -o charles.jar
sudo mv /usr/lib/charles-proxy/charles.jar
`
