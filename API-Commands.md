| Plugin Src | Module | Controller | Command | Parameters |
|--------|--------|--------|--------|--------|
|benchmarks/iperf|iperf|Instance|query|() {|
|benchmarks/iperf|iperf|Instance|set|() {|
|**benchmarks/iperf**|**iperf**|**Service**|**restart**|**()**|
|**benchmarks/iperf**|**iperf**|**Service**|**start**|**()**|
|**benchmarks/iperf**|**iperf**|**Service**|**status**|**()**|
|**benchmarks/iperf**|**iperf**|**Service**|**stop**|**()**|
|**devel/helloworld**|**HelloWorld**|**Service**|**reload**|**()**|
|devel/helloworld|HelloWorld|Service|test|()|
|devel/helloworld|HelloWorld|Settings|get|()|
|devel/helloworld|HelloWorld|Settings|set|()|
|mail/postfix|Postfix|Antispam|get|()|
|mail/postfix|Postfix|Antispam|set|()|
|mail/postfix|Postfix|Domain|addDomain|()|
|mail/postfix|Postfix|Domain|delDomain|($uuid)|
|mail/postfix|Postfix|Domain|get|()|
|mail/postfix|Postfix|Domain|getDomain|($uuid = null)|
|mail/postfix|Postfix|Domain|searchDomain|()|
|mail/postfix|Postfix|Domain|set|()|
|mail/postfix|Postfix|Domain|setDomain|($uuid)|
|mail/postfix|Postfix|Domain|toggleDomain|($uuid)|
|mail/postfix|Postfix|Recipient|addRecipient|()|
|mail/postfix|Postfix|Recipient|delRecipient|($uuid)|
|mail/postfix|Postfix|Recipient|get|()|
|mail/postfix|Postfix|Recipient|getRecipient|($uuid = null)|
|mail/postfix|Postfix|Recipient|searchRecipient|()|
|mail/postfix|Postfix|Recipient|set|()|
|mail/postfix|Postfix|Recipient|setRecipient|($uuid)|
|mail/postfix|Postfix|Recipient|toggleRecipient|($uuid)|
|mail/postfix|Postfix|Sender|addSender|()|
|mail/postfix|Postfix|Sender|delSender|($uuid)|
|mail/postfix|Postfix|Sender|get|()|
|mail/postfix|Postfix|Sender|getSender|($uuid = null)|
|mail/postfix|Postfix|Sender|searchSender|()|
|mail/postfix|Postfix|Sender|set|()|
|mail/postfix|Postfix|Sender|setSender|($uuid)|
|mail/postfix|Postfix|Sender|toggleSender|($uuid)|
|mail/postfix|Postfix|Service|checkrspamd|()|
|**mail/postfix**|**Postfix**|**Service**|**reconfigure**|**()**|
|**net/arp-scan**|**ARPscanner**|**Service**|**check**|**()**|
|**net/arp-scan**|**ARPscanner**|**Service**|**start**|**()**|
|**net/arp-scan**|**ARPscanner**|**Service**|**status**|**()**|
|**net/arp-scan**|**ARPscanner**|**Service**|**stop**|**()**|
|**net/arp-scan**|**ARPscanner**|**Settings**|**get**|**()**|
|net/arp-scan|ARPscanner|Settings|set|()|
|net/freeradius|Freeradius|Client|addClient|()|
|net/freeradius|Freeradius|Client|delClient|($uuid)|
|net/freeradius|Freeradius|Client|get|()|
|net/freeradius|Freeradius|Client|getClient|($uuid = null)|
|net/freeradius|Freeradius|Client|searchClient|()|
|net/freeradius|Freeradius|Client|set|()|
|net/freeradius|Freeradius|Client|setClient|($uuid)|
|net/freeradius|Freeradius|Client|toggleClient|($uuid)|
|net/freeradius|Freeradius|Eap|get|()|
|net/freeradius|Freeradius|Eap|set|()|
|net/freeradius|Freeradius|General|get|()|
|net/freeradius|Freeradius|General|set|()|
|**net/freeradius**|**Freeradius**|**Service**|**reconfigure**|**()**|
|**net/freeradius**|**Freeradius**|**Service**|**restart**|**()**|
|**net/freeradius**|**Freeradius**|**Service**|**start**|**()**|
|**net/freeradius**|**Freeradius**|**Service**|**status**|**()**|
|**net/freeradius**|**Freeradius**|**Service**|**stop**|**()**|
|net/freeradius|Freeradius|User|addUser|()|
|net/freeradius|Freeradius|User|delUser|($uuid)|
|net/freeradius|Freeradius|User|get|()|
|net/freeradius|Freeradius|User|getUser|($uuid = null)|
|net/freeradius|Freeradius|User|searchUser|()|
|net/freeradius|Freeradius|User|set|()|
|net/freeradius|Freeradius|User|setUser|($uuid)|
|net/freeradius|Freeradius|User|toggleUser|($uuid)|
|net/frr|Quagga|Bgp|addAspath|()|
|net/frr|Quagga|Bgp|addNeighbor|()|
|net/frr|Quagga|Bgp|addPrefixlist|()|
|net/frr|Quagga|Bgp|addRoutemap|()|
|net/frr|Quagga|Bgp|delAspath|($uuid)|
|net/frr|Quagga|Bgp|delNeighbor|($uuid)|
|net/frr|Quagga|Bgp|delPrefixlist|($uuid)|
|net/frr|Quagga|Bgp|delRoutemap|($uuid)|
|net/frr|Quagga|Bgp|get|()|
|net/frr|Quagga|Bgp|getAspath|($uuid = null)|
|net/frr|Quagga|Bgp|getNeighbor|($uuid = null)|
|net/frr|Quagga|Bgp|getPrefixlist|($uuid = null)|
|net/frr|Quagga|Bgp|getRoutemap|($uuid = null)|
|net/frr|Quagga|Bgp|searchAspath|()|
|net/frr|Quagga|Bgp|searchNeighbor|()|
|net/frr|Quagga|Bgp|searchPrefixlist|()|
|net/frr|Quagga|Bgp|searchRoutemap|()|
|net/frr|Quagga|Bgp|set|()|
|net/frr|Quagga|Bgp|setAspath|($uuid)|
|net/frr|Quagga|Bgp|setNeighbor|($uuid)|
|net/frr|Quagga|Bgp|setPrefixlist|($uuid)|
|net/frr|Quagga|Bgp|setRoutemap|($uuid)|
|net/frr|Quagga|Bgp|toggleAspath|($uuid)|
|net/frr|Quagga|Bgp|toggleNeighbor|($uuid)|
|net/frr|Quagga|Bgp|togglePrefixlist|($uuid)|
|net/frr|Quagga|Bgp|toggleRoutemap|($uuid)|
|net/frr|Quagga|Diagnostics|generalroutes|()|
|net/frr|Quagga|Diagnostics|generalroutes6|()|
|net/frr|Quagga|Diagnostics|log|()|
|net/frr|Quagga|Diagnostics|ospfdatabase|()|
|net/frr|Quagga|Diagnostics|ospfinterface|()|
|net/frr|Quagga|Diagnostics|ospfneighbor|()|
|net/frr|Quagga|Diagnostics|ospfoverview|()|
|net/frr|Quagga|Diagnostics|ospfroute|()|
|net/frr|Quagga|Diagnostics|ospfv3database|()|
|net/frr|Quagga|Diagnostics|ospfv3interface|()|
|net/frr|Quagga|Diagnostics|ospfv3neighbor|()|
|net/frr|Quagga|Diagnostics|ospfv3overview|()|
|net/frr|Quagga|Diagnostics|ospfv3route|()|
|net/frr|Quagga|Diagnostics|showipbgp|()|
|net/frr|Quagga|Diagnostics|showipbgpsummary|()|
|net/frr|Quagga|Diagnostics|showrunningconfig|()|
|net/frr|Quagga|General|get|()|
|net/frr|Quagga|General|set|()|
|net/frr|Quagga|Ospf6settings|addInterface|()|
|net/frr|Quagga|Ospf6settings|delInterface|($uuid)|
|net/frr|Quagga|Ospf6settings|get|()|
|net/frr|Quagga|Ospf6settings|getInterface|($uuid = null)|
|net/frr|Quagga|Ospf6settings|searchInterface|()|
|net/frr|Quagga|Ospf6settings|set|()|
|net/frr|Quagga|Ospf6settings|setInterface|($uuid)|
|net/frr|Quagga|Ospf6settings|toggleInterface|($uuid)|
|net/frr|Quagga|Ospfsettings|addInterface|()|
|net/frr|Quagga|Ospfsettings|addNetwork|()|
|net/frr|Quagga|Ospfsettings|addPrefixlist|()|
|net/frr|Quagga|Ospfsettings|delInterface|($uuid)|
|net/frr|Quagga|Ospfsettings|delNetwork|($uuid)|
|net/frr|Quagga|Ospfsettings|delPrefixlist|($uuid)|
|net/frr|Quagga|Ospfsettings|get|()|
|net/frr|Quagga|Ospfsettings|getInterface|($uuid = null)|
|net/frr|Quagga|Ospfsettings|getNetwork|($uuid = null)|
|net/frr|Quagga|Ospfsettings|getPrefixlist|($uuid = null)|
|net/frr|Quagga|Ospfsettings|searchInterface|()|
|net/frr|Quagga|Ospfsettings|searchNetwork|()|
|net/frr|Quagga|Ospfsettings|searchPrefixlist|()|
|net/frr|Quagga|Ospfsettings|set|()|
|net/frr|Quagga|Ospfsettings|setInterface|($uuid)|
|net/frr|Quagga|Ospfsettings|setNetwork|($uuid)|
|net/frr|Quagga|Ospfsettings|setPrefixlist|($uuid)|
|net/frr|Quagga|Ospfsettings|toggleInterface|($uuid)|
|net/frr|Quagga|Ospfsettings|toggleNetwork|($uuid)|
|net/frr|Quagga|Ospfsettings|togglePrefixlist|($uuid)|
|net/frr|Quagga|Rip|get|()|
|net/frr|Quagga|Rip|set|()|
|**net/frr**|**Quagga**|**Service**|**reconfigure**|**()**|
|**net/frr**|**Quagga**|**Service**|**restart**|**()**|
|**net/frr**|**Quagga**|**Service**|**start**|**()**|
|**net/frr**|**Quagga**|**Service**|**status**|**()**|
|**net/frr**|**Quagga**|**Service**|**stop**|**()**|
|**net/haproxy**|**HAProxy**|**Service**|**configtest**|**()**|
|net/haproxy|HAProxy|Settings|addAcl|()|
|net/haproxy|HAProxy|Settings|addAction|()|
|net/haproxy|HAProxy|Settings|addBackend|()|
|net/haproxy|HAProxy|Settings|addErrorfile|()|
|net/haproxy|HAProxy|Settings|addFrontend|()|
|net/haproxy|HAProxy|Settings|addHealthcheck|()|
|net/haproxy|HAProxy|Settings|addLua|()|
|net/haproxy|HAProxy|Settings|addServer|()|
|net/haproxy|HAProxy|Settings|delAcl|($uuid)|
|net/haproxy|HAProxy|Settings|delAction|($uuid)|
|net/haproxy|HAProxy|Settings|delBackend|($uuid)|
|net/haproxy|HAProxy|Settings|delErrorfile|($uuid)|
|net/haproxy|HAProxy|Settings|delFrontend|($uuid)|
|net/haproxy|HAProxy|Settings|delHealthcheck|($uuid)|
|net/haproxy|HAProxy|Settings|delLua|($uuid)|
|net/haproxy|HAProxy|Settings|delServer|($uuid)|
|net/haproxy|HAProxy|Settings|get|()|
|net/haproxy|HAProxy|Settings|getAcl|($uuid = null)|
|net/haproxy|HAProxy|Settings|getAction|($uuid = null)|
|net/haproxy|HAProxy|Settings|getBackend|($uuid = null)|
|net/haproxy|HAProxy|Settings|getErrorfile|($uuid = null)|
|net/haproxy|HAProxy|Settings|getFrontend|($uuid = null)|
|net/haproxy|HAProxy|Settings|getHealthcheck|($uuid = null)|
|net/haproxy|HAProxy|Settings|getLua|($uuid = null)|
|net/haproxy|HAProxy|Settings|getServer|($uuid = null)|
|net/haproxy|HAProxy|Settings|searchAcls|()|
|net/haproxy|HAProxy|Settings|searchActions|()|
|net/haproxy|HAProxy|Settings|searchBackends|()|
|net/haproxy|HAProxy|Settings|searchErrorfiles|()|
|net/haproxy|HAProxy|Settings|searchFrontends|()|
|net/haproxy|HAProxy|Settings|searchHealthchecks|()|
|net/haproxy|HAProxy|Settings|searchLuas|()|
|net/haproxy|HAProxy|Settings|searchServers|()|
|net/haproxy|HAProxy|Settings|set|()|
|net/haproxy|HAProxy|Settings|setAcl|($uuid)|
|net/haproxy|HAProxy|Settings|setAction|($uuid)|
|net/haproxy|HAProxy|Settings|setBackend|($uuid)|
|net/haproxy|HAProxy|Settings|setErrorfile|($uuid)|
|net/haproxy|HAProxy|Settings|setFrontend|($uuid)|
|net/haproxy|HAProxy|Settings|setHealthcheck|($uuid)|
|net/haproxy|HAProxy|Settings|setLua|($uuid)|
|net/haproxy|HAProxy|Settings|setServer|($uuid)|
|net/haproxy|HAProxy|Settings|toggleBackend|($uuid, $enabled = null)|
|net/haproxy|HAProxy|Settings|toggleFrontend|($uuid, $enabled = null)|
|net/haproxy|HAProxy|Settings|toggleLua|($uuid, $enabled = null)|
|net/haproxy|HAProxy|Statistics|counters|($zoneid = 0)|
|net/haproxy|HAProxy|Statistics|info|($zoneid = 0)|
|net/haproxy|HAProxy|Statistics|tables|($zoneid = 0)|
|**net/mdns-repeater**|**MDNSRepeater**|**Service**|**restart**|**()**|
|**net/mdns-repeater**|**MDNSRepeater**|**Service**|**start**|**()**|
|**net/mdns-repeater**|**MDNSRepeater**|**Service**|**status**|**()**|
|**net/mdns-repeater**|**MDNSRepeater**|**Service**|**stop**|**()**|
|net/siproxd|Siproxd|Domain|addDomain|()|
|net/siproxd|Siproxd|Domain|delDomain|($uuid)|
|net/siproxd|Siproxd|Domain|get|()|
|net/siproxd|Siproxd|Domain|getDomain|($uuid = null)|
|net/siproxd|Siproxd|Domain|searchDomain|()|
|net/siproxd|Siproxd|Domain|set|()|
|net/siproxd|Siproxd|Domain|setDomain|($uuid)|
|net/siproxd|Siproxd|Domain|toggleDomain|($uuid)|
|net/siproxd|Siproxd|General|get|()|
|net/siproxd|Siproxd|General|set|()|
|**net/siproxd**|**Siproxd**|**Service**|**reconfigure**|**()**|
|**net/siproxd**|**Siproxd**|**Service**|**restart**|**()**|
|net/siproxd|Siproxd|Service|showregistrations|()|
|**net/siproxd**|**Siproxd**|**Service**|**start**|**()**|
|**net/siproxd**|**Siproxd**|**Service**|**status**|**()**|
|**net/siproxd**|**Siproxd**|**Service**|**stop**|**()**|
|net/siproxd|Siproxd|User|addUser|()|
|net/siproxd|Siproxd|User|delUser|($uuid)|
|net/siproxd|Siproxd|User|get|()|
|net/siproxd|Siproxd|User|getUser|($uuid = null)|
|net/siproxd|Siproxd|User|searchUser|()|
|net/siproxd|Siproxd|User|set|()|
|net/siproxd|Siproxd|User|setUser|($uuid)|
|net/siproxd|Siproxd|User|toggleUser|($uuid)|
|net/zerotier|Zerotier|Network|add|()|
|net/zerotier|Zerotier|Network|del|($uuid = null)|
|net/zerotier|Zerotier|Network|get|($uuid = null)|
|net/zerotier|Zerotier|Network|info|($uuid = null)|
|net/zerotier|Zerotier|Network|search|()|
|net/zerotier|Zerotier|Network|set|($uuid = null)|
|net/zerotier|Zerotier|Network|toggle|($uuid = null)|
|net/zerotier|Zerotier|Settings|get|()|
|net/zerotier|Zerotier|Settings|set|()|
|net/zerotier|Zerotier|Settings|status|()|
|**net-mgmt/collectd**|**Collectd**|**General**|**get**|**()**|
|**net-mgmt/collectd**|**Collectd**|**General**|**set**|**()**|
|**net-mgmt/collectd**|**Collectd**|**Service**|**reconfigure**|**()**|
|**net-mgmt/collectd**|**Collectd**|**Service**|**restart**|**()**|
|**net-mgmt/collectd**|**Collectd**|**Service**|**start**|**()**|
|**net-mgmt/collectd**|**Collectd**|**Service**|**status**|**()**|
|**net-mgmt/collectd**|**Collectd**|**Service**|**stop**|**()**|
|net-mgmt/lldpd|Lldpd|Service|neighbor|()|
|net-mgmt/telegraf|Telegraf|General|get|()|
|net-mgmt/telegraf|Telegraf|General|set|()|
|net-mgmt/telegraf|Telegraf|Input|get|()|
|net-mgmt/telegraf|Telegraf|Input|set|()|
|net-mgmt/telegraf|Telegraf|Output|get|()|
|net-mgmt/telegraf|Telegraf|Output|set|()|
|**net-mgmt/telegraf**|**Telegraf**|**Service**|**reconfigure**|**()**|
|**net-mgmt/telegraf**|**Telegraf**|**Service**|**restart**|**()**|
|**net-mgmt/telegraf**|**Telegraf**|**Service**|**start**|**()**|
|**net-mgmt/telegraf**|**Telegraf**|**Service**|**status**|**()**|
|**net-mgmt/telegraf**|**Telegraf**|**Service**|**stop**|**()**|
|**net-mgmt/zabbix-agent**|**ZabbixAgent**|**Service**|**reconfigure**|**()**|
|**net-mgmt/zabbix-agent**|**ZabbixAgent**|**Service**|**restart**|**()**|
|**net-mgmt/zabbix-agent**|**ZabbixAgent**|**Service**|**start**|**()**|
|**net-mgmt/zabbix-agent**|**ZabbixAgent**|**Service**|**status**|**()**|
|**net-mgmt/zabbix-agent**|**ZabbixAgent**|**Service**|**stop**|**()**|
|net-mgmt/zabbix-proxy|Zabbixproxy|General|get|()|
|net-mgmt/zabbix-proxy|Zabbixproxy|General|set|()|
|**net-mgmt/zabbix-proxy**|**Zabbixproxy**|**Service**|**reconfigure**|**()**|
|**net-mgmt/zabbix-proxy**|**Zabbixproxy**|**Service**|**restart**|**()**|
|**net-mgmt/zabbix-proxy**|**Zabbixproxy**|**Service**|**start**|**()**|
|**net-mgmt/zabbix-proxy**|**Zabbixproxy**|**Service**|**status**|**()**|
|**net-mgmt/zabbix-proxy**|**Zabbixproxy**|**Service**|**stop**|**()**|
|security/acme-client|AcmeClient|Accounts|add|()|
|security/acme-client|AcmeClient|Accounts|del|($uuid)|
|security/acme-client|AcmeClient|Accounts|get|($uuid = null)|
|security/acme-client|AcmeClient|Accounts|search|()|
|security/acme-client|AcmeClient|Accounts|set|($uuid)|
|security/acme-client|AcmeClient|Accounts|toggle|($uuid, $enabled = null)|
|security/acme-client|AcmeClient|Actions|add|()|
|security/acme-client|AcmeClient|Actions|del|($uuid)|
|security/acme-client|AcmeClient|Actions|get|($uuid = null)|
|security/acme-client|AcmeClient|Actions|search|()|
|security/acme-client|AcmeClient|Actions|set|($uuid)|
|security/acme-client|AcmeClient|Actions|toggle|($uuid, $enabled = null)|
|security/acme-client|AcmeClient|Certificates|add|()|
|security/acme-client|AcmeClient|Certificates|del|($uuid)|
|security/acme-client|AcmeClient|Certificates|get|($uuid = null)|
|security/acme-client|AcmeClient|Certificates|revoke|($uuid)|
|security/acme-client|AcmeClient|Certificates|search|()|
|security/acme-client|AcmeClient|Certificates|set|($uuid)|
|security/acme-client|AcmeClient|Certificates|sign|($uuid)|
|security/acme-client|AcmeClient|Certificates|toggle|($uuid, $enabled = null)|
|**security/acme-client**|**AcmeClient**|**Service**|**configtest**|**()**|
|**security/acme-client**|**AcmeClient**|**Service**|**reconfigure**|**()**|
|**security/acme-client**|**AcmeClient**|**Service**|**restart**|**()**|
|security/acme-client|AcmeClient|Service|signallcerts|()|
|**security/acme-client**|**AcmeClient**|**Service**|**start**|**()**|
|**security/acme-client**|**AcmeClient**|**Service**|**status**|**()**|
|**security/acme-client**|**AcmeClient**|**Service**|**stop**|**()**|
|security/acme-client|AcmeClient|Settings|fetchCronIntegration|()|
|security/acme-client|AcmeClient|Settings|fetchHAProxyIntegration|()|
|security/acme-client|AcmeClient|Validations|add|()|
|security/acme-client|AcmeClient|Validations|del|($uuid)|
|security/acme-client|AcmeClient|Validations|get|($uuid = null)|
|security/acme-client|AcmeClient|Validations|search|()|
|security/acme-client|AcmeClient|Validations|set|($uuid)|
|security/acme-client|AcmeClient|Validations|toggle|($uuid, $enabled = null)|
|**security/clamav**|**ClamAV**|**Service**|**freshclam**|**()**|
|**security/clamav**|**ClamAV**|**Service**|**version**|**()**|
|**security/tinc**|**Tinc**|**Service**|**reconfigure**|**()**|
|**security/tinc**|**Tinc**|**Service**|**restart**|**()**|
|**security/tinc**|**Tinc**|**Service**|**start**|**()**|
|**security/tinc**|**Tinc**|**Service**|**stop**|**()**|
|security/tinc|Tinc|Settings|delHost|($uuid)|
|security/tinc|Tinc|Settings|delNetwork|($uuid)|
|security/tinc|Tinc|Settings|getHost|($uuid = null)|
|security/tinc|Tinc|Settings|getNetwork|($uuid = null)|
|security/tinc|Tinc|Settings|searchHost|()|
|security/tinc|Tinc|Settings|searchNetwork|()|
|security/tinc|Tinc|Settings|setHost|($uuid = null)|
|security/tinc|Tinc|Settings|setNetwork|($uuid = null)|
|security/tinc|Tinc|Settings|toggleHost|($uuid, $enabled = null)|
|security/tinc|Tinc|Settings|toggleNetwork|($uuid, $enabled = null)|
|security/tor|Tor|Exitacl|addacl|()|
|security/tor|Tor|Exitacl|delacl|($uuid)|
|security/tor|Tor|Exitacl|getacl|($uuid = null)|
|security/tor|Tor|Exitacl|searchacl|()|
|security/tor|Tor|Exitacl|setacl|($uuid)|
|security/tor|Tor|Exitacl|toggleacl|($uuid)|
|security/tor|Tor|General|addhidservauth|()|
|security/tor|Tor|General|delhidservauth|($uuid)|
|security/tor|Tor|General|gethidservauth|($uuid = null)|
|security/tor|Tor|General|searchhidservauth|()|
|security/tor|Tor|General|set|()|
|security/tor|Tor|General|sethidservauth|($uuid)|
|security/tor|Tor|General|togglehidservauth|($uuid)|
|security/tor|Tor|Hiddenservice|addservice|()|
|security/tor|Tor|Hiddenservice|delservice|($uuid)|
|security/tor|Tor|Hiddenservice|getservice|($uuid = null)|
|security/tor|Tor|Hiddenservice|searchservice|()|
|security/tor|Tor|Hiddenservice|setservice|($uuid)|
|security/tor|Tor|Hiddenservice|toggleservice|($uuid)|
|security/tor|Tor|Hiddenserviceacl|addacl|()|
|security/tor|Tor|Hiddenserviceacl|delacl|($uuid)|
|security/tor|Tor|Hiddenserviceacl|getacl|($uuid = null)|
|security/tor|Tor|Hiddenserviceacl|searchacl|()|
|security/tor|Tor|Hiddenserviceacl|setacl|($uuid)|
|security/tor|Tor|Hiddenserviceacl|toggleacl|($uuid)|
|security/tor|Tor|Service|circuits|()|
|security/tor|Tor|Service|get_hidden_services|()|
|**security/tor**|**Tor**|**Service**|**reconfigure**|**()**|
|**security/tor**|**Tor**|**Service**|**restart**|**()**|
|**security/tor**|**Tor**|**Service**|**start**|**()**|
|**security/tor**|**Tor**|**Service**|**status**|**()**|
|**security/tor**|**Tor**|**Service**|**stop**|**()**|
|security/tor|Tor|Service|streams|()|
|security/tor|Tor|Socksacl|addacl|()|
|security/tor|Tor|Socksacl|delacl|($uuid)|
|security/tor|Tor|Socksacl|getacl|($uuid = null)|
|security/tor|Tor|Socksacl|searchacl|()|
|security/tor|Tor|Socksacl|setacl|($uuid)|
|security/tor|Tor|Socksacl|toggleacl|($uuid)|
|**sysutils/monit**|**Monit**|**Service**|**configtest**|**()**|
|**sysutils/monit**|**Monit**|**Service**|**reload**|**()**|
|**sysutils/monit**|**Monit**|**Service**|**restart**|**()**|
|**sysutils/monit**|**Monit**|**Service**|**start**|**()**|
|**sysutils/monit**|**Monit**|**Service**|**status**|**()**|
|**sysutils/monit**|**Monit**|**Service**|**stop**|**()**|
|sysutils/monit|Monit|Settings|addAlert|()|
|sysutils/monit|Monit|Settings|addService|()|
|sysutils/monit|Monit|Settings|addTest|()|
|sysutils/monit|Monit|Settings|delAlert|($uuid = null)|
|sysutils/monit|Monit|Settings|delService|($uuid = null)|
|sysutils/monit|Monit|Settings|delTest|($uuid = null)|
|sysutils/monit|Monit|Settings|getAlert|($uuid = null)|
|sysutils/monit|Monit|Settings|getGeneral|()|
|sysutils/monit|Monit|Settings|getService|($uuid = null)|
|sysutils/monit|Monit|Settings|getTest|($uuid = null)|
|sysutils/monit|Monit|Settings|searchAlert|()|
|sysutils/monit|Monit|Settings|searchService|()|
|sysutils/monit|Monit|Settings|searchTest|()|
|sysutils/monit|Monit|Settings|setAlert|($uuid = null)|
|sysutils/monit|Monit|Settings|setGeneral|()|
|sysutils/monit|Monit|Settings|setService|($uuid = null)|
|sysutils/monit|Monit|Settings|setTest|($uuid = null)|
|sysutils/monit|Monit|Settings|toggleAlert|($uuid)|
|sysutils/monit|Monit|Settings|toggleService|($uuid)|
|sysutils/monit|Monit|Status|get|()|
|**sysutils/nut**|**Nut**|**Service**|**reconfigure**|**()**|
|**sysutils/nut**|**Nut**|**Service**|**restart**|**()**|
|**sysutils/nut**|**Nut**|**Service**|**start**|**()**|
|**sysutils/nut**|**Nut**|**Service**|**status**|**()**|
|**sysutils/nut**|**Nut**|**Service**|**stop**|**()**|
|sysutils/scp-backup|ScpBackup|General|get|()|
|sysutils/scp-backup|ScpBackup|General|set|()|
|www/c-icap|CICAP|Service|checkclamav|()|
|www/web-proxy-sso|ProxySSO|Service|createkeytab|()|
|www/web-proxy-sso|ProxySSO|Service|deletekeytab|()|
|www/web-proxy-sso|ProxySSO|Service|getCheckList|()|
|www/web-proxy-sso|ProxySSO|Service|showkeytab|()|
|www/web-proxy-sso|ProxySSO|Service|testkerblogin|()|
|www/web-proxy-useracl|ProxyUserACL|Settings|addACL|()|
|www/web-proxy-useracl|ProxyUserACL|Settings|delACL|($uuid)|
|www/web-proxy-useracl|ProxyUserACL|Settings|getACL|($uuid = null)|
|www/web-proxy-useracl|ProxyUserACL|Settings|searchACL|()|
|www/web-proxy-useracl|ProxyUserACL|Settings|setACL|($uuid)|
|www/web-proxy-useracl|ProxyUserACL|Settings|updownACL|($uuid)|
||CaptivePortal|Access|logoff|($zoneid = 0)|
||CaptivePortal|Access|logon|($zoneid = 0)|
||CaptivePortal|Access|status|($zoneid = 0)|
||**CaptivePortal**|**Service**|**delTemplate**|**($uuid)**|
||**CaptivePortal**|**Service**|**getTemplate**|**($fileid = null)**|
||**CaptivePortal**|**Service**|**reconfigure**|**()**|
||**CaptivePortal**|**Service**|**saveTemplate**|**()**|
||**CaptivePortal**|**Service**|**searchTemplates**|**()**|
||CaptivePortal|Session|disconnect|($zoneid = 0)|
||CaptivePortal|Session|list|($zoneid = 0)|
||CaptivePortal|Session|zones|()|
||**CaptivePortal**|**Settings**|**addZone**|**()**|
||CaptivePortal|Settings|delZone|($uuid)|
||**CaptivePortal**|**Settings**|**getZone**|**($uuid = null)**|
||**CaptivePortal**|**Settings**|**searchZones**|**()**|
||CaptivePortal|Settings|setZone|($uuid)|
||**CaptivePortal**|**Settings**|**toggleZone**|**($uuid, $enabled = null)**|
||CaptivePortal|Voucher|dropExpiredVouchers|($provider, $group)|
||CaptivePortal|Voucher|dropVoucherGroup|($provider, $group)|
||CaptivePortal|Voucher|expireVoucher|($provider)|
||CaptivePortal|Voucher|generateVouchers|($provider)|
||**CaptivePortal**|**Voucher**|**listProviders**|**()**|
||CaptivePortal|Voucher|listVoucherGroups|($provider)|
||CaptivePortal|Voucher|listVouchers|($provider, $group)|
||**Core**|**Firmware**|**audit**|**()**|
||**Core**|**Firmware**|**changelog**|**($version)**|
||Core|Firmware|details|($package)|
||**Core**|**Firmware**|**getFirmwareConfig**|**()**|
||**Core**|**Firmware**|**getFirmwareOptions**|**()**|
||Core|Firmware|health|()|
||**Core**|**Firmware**|**info**|**()**|
||**Core**|**Firmware**|**install**|**($pkg_name)**|
||Core|Firmware|license|($package)|
||**Core**|**Firmware**|**lock**|**($pkg_name)**|
||Core|Firmware|poweroff|()|
||Core|Firmware|reboot|()|
||**Core**|**Firmware**|**reinstall**|**($pkg_name)**|
||**Core**|**Firmware**|**remove**|**($pkg_name)**|
||Core|Firmware|running|()|
||**Core**|**Firmware**|**setFirmwareConfig**|**()**|
||**Core**|**Firmware**|**status**|**()**|
||**Core**|**Firmware**|**unlock**|**($pkg_name)**|
||**Core**|**Firmware**|**upgrade**|**()**|
||**Core**|**Firmware**|**upgradestatus**|**()**|
||Core|Menu|search|()|
||Core|Menu|tree|()|
||**Cron**|**Service**|**reconfigure**|**()**|
||Cron|Settings|addJob|()|
||Cron|Settings|delJob|($uuid)|
||**Cron**|**Settings**|**getJob**|**($uuid = null)**|
||**Cron**|**Settings**|**searchJobs**|**()**|
||Cron|Settings|setJob|($uuid)|
||**Cron**|**Settings**|**toggleJob**|**($uuid)**|
||Diagnostics|Activity|getActivity|()|
||Diagnostics|Dns|reverse_lookup|()|
||Diagnostics|Firewall|log|()|
||**Diagnostics**|**Interface**|**flushArp**|**()**|
||**Diagnostics**|**Interface**|**getArp**|**()**|
||Diagnostics|Interface|getInterfaceNames|()|
||Diagnostics|Interface|getNdp|()|
||**Diagnostics**|**Interface**|**getRoutes**|**()**|
||Diagnostics|Netflow|cacheStats|()|
||Diagnostics|Netflow|getconfig|()|
||Diagnostics|Netflow|isEnabled|()|
||**Diagnostics**|**Netflow**|**reconfigure**|**()**|
||Diagnostics|Netflow|setconfig|()|
||**Diagnostics**|**Netflow**|**status**|**()**|
||Diagnostics|Networkinsight|export|(|
||Diagnostics|Networkinsight|getInterfaces|()|
||Diagnostics|Networkinsight|getMetadata|()|
||Diagnostics|Networkinsight|getProtocols|()|
||Diagnostics|Networkinsight|getServices|()|
||Diagnostics|Networkinsight|timeserie|(|
||Diagnostics|Networkinsight|top|(|
||Diagnostics|Systemhealth|getInterfaces|()|
||**Diagnostics**|**Systemhealth**|**getRRDlist**|**()**|
||**Diagnostics**|**Systemhealth**|**getSystemHealth**|**(**|
||IDS|Service|dropAlertLog|()|
||IDS|Service|getAlertInfo|($alertId, $fileid = "")|
||IDS|Service|getAlertLogs|()|
||**IDS**|**Service**|**queryAlerts**|**()**|
||**IDS**|**Service**|**reconfigure**|**()**|
||IDS|Service|reloadRules|()|
||IDS|Service|updateRules|($wait = null)|
||**IDS**|**Settings**|**addUserRule**|**()**|
||IDS|Settings|delUserRule|($uuid)|
||IDS|Settings|getRuleInfo|($sid = null)|
||IDS|Settings|getRuleset|($id)|
||IDS|Settings|getRulesetproperties|()|
||**IDS**|**Settings**|**getUserRule**|**($uuid = null)**|
||IDS|Settings|listRuleClasstypes|()|
||IDS|Settings|listRulesets|()|
||IDS|Settings|searchInstalledRules|()|
||**IDS**|**Settings**|**searchUserRule**|**()**|
||IDS|Settings|setRule|($sid)|
||IDS|Settings|setRuleset|($filename)|
||IDS|Settings|setRulesetproperties|()|
||IDS|Settings|setUserRule|($uuid)|
||**IDS**|**Settings**|**toggleRule**|**($sids, $enabled = null)**|
||**IDS**|**Settings**|**toggleRuleset**|**($filenames, $enabled = null)**|
||**IDS**|**Settings**|**toggleUserRule**|**($uuid, $enabled = null)**|
||**Proxy**|**Service**|**downloadacls**|**()**|
||**Proxy**|**Service**|**fetchacls**|**()**|
||**Proxy**|**Settings**|**addRemoteBlacklist**|**()**|
||**Proxy**|**Settings**|**delRemoteBlacklist**|**($uuid)**|
||Proxy|Settings|fetchRBCron|()|
||Proxy|Settings|get|()|
||**Proxy**|**Settings**|**getRemoteBlacklist**|**($uuid = null)**|
||**Proxy**|**Settings**|**searchRemoteBlacklists**|**()**|
||Proxy|Settings|set|()|
||Proxy|Settings|setRemoteBlacklist|($uuid)|
||**Proxy**|**Settings**|**toggleRemoteBlacklist**|**($uuid)**|
||Routes|Routes|addroute|()|
||Routes|Routes|delroute|($uuid)|
||Routes|Routes|getroute|($uuid = null)|
||Routes|Routes|reconfigure|()|
||**Routes**|**Routes**|**searchroute**|**()**|
||Routes|Routes|setroute|($uuid)|
||**Routes**|**Routes**|**toggleroute**|**($uuid, $disabled = null)**|
||TrafficShaper|Service|flushreload|()|
||**TrafficShaper**|**Service**|**reconfigure**|**()**|
||TrafficShaper|Settings|addPipe|()|
||TrafficShaper|Settings|addQueue|()|
||TrafficShaper|Settings|addRule|()|
||TrafficShaper|Settings|delPipe|($uuid)|
||TrafficShaper|Settings|delQueue|($uuid)|
||TrafficShaper|Settings|delRule|($uuid)|
||TrafficShaper|Settings|getPipe|($uuid = null)|
||TrafficShaper|Settings|getQueue|($uuid = null)|
||TrafficShaper|Settings|getRule|($uuid = null)|
||**TrafficShaper**|**Settings**|**searchPipes**|**()**|
||**TrafficShaper**|**Settings**|**searchQueues**|**()**|
||TrafficShaper|Settings|searchRules|()|
||TrafficShaper|Settings|setPipe|($uuid)|
||TrafficShaper|Settings|setQueue|($uuid)|
||TrafficShaper|Settings|setRule|($uuid)|
||**TrafficShaper**|**Settings**|**togglePipe**|**($uuid, $enabled = null)**|
||**TrafficShaper**|**Settings**|**toggleQueue**|**($uuid, $enabled = null)**|
||Unbound|Diagnostics|dumpcache|()|
||Unbound|Diagnostics|dumpinfra|()|
||Unbound|Diagnostics|listinsecure|()|
||Unbound|Diagnostics|listlocaldata|()|
||Unbound|Diagnostics|listlocalzones|()|
||Unbound|Diagnostics|stats|()|
