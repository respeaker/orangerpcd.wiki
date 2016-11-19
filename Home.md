#API documents
###protocol 
OrangeRPCD implements JSON RPC protocol as it is commonly defined. The protocol thus supports four types of messages: 
```sh
CALL:   {"jsonrpc":"2.0","id":1,"method":"...","params":[...]}
RESULT: {"jsonrpc":"2.0","id":1,"result":{...}}
ERROR:  {"jsonrpc":"2.0","id":1,"error":"..."}
EVENT:  {"jsonrpc":"2.0","method":"...","params":[...]}
```
Any other messages are invalid and should be ignored by the server. 
###authentication

***1. You should connect the websocket first. orangerpcd's path is ws://IP/websocket/.***

***2. Get the token.***
```sh
 {"jsonrpc":"2.0","id":0,"method":"challenge","params":[]}
```
received
```sh
 {"jsonrpc":"2.0","id":0,"result":{"token":"5e37f020"}}
```
You can set different id. It's chosen by the front web page.
eg:
```sh
11:41:24	command:	/send \ {"jsonrpc":"2.0","id":21,"method":"challenge","params":[]}
11:41:24	sent:	 {"jsonrpc":"2.0","id":21,"method":"challenge","params":[]}
11:41:24	received:	{"jsonrpc":"2.0","id":21,"result":{"token":"5e37f020"}}
11:41:40	command:	/send \ {"jsonrpc":"2.0","id":21,"method":"challenge","params":[]}
11:41:40	sent:	 {"jsonrpc":"2.0","id":21,"method":"challenge","params":[]}
11:41:40	received:	{"jsonrpc":"2.0","id":21,"result":{"token":"5e37f020"}}
11:41:46	command:	/send \ {"jsonrpc":"2.0","id":14,"method":"challenge","params":[]}
11:41:46	sent:	 {"jsonrpc":"2.0","id":14,"method":"challenge","params":[]}
11:41:46	received:	{"jsonrpc":"2.0","id":14,"result":{"token":"5e37f020"}}
11:41:51	command:	/send \ {"jsonrpc":"2.0","id":10,"method":"challenge","params":[]}
11:41:51	sent:	 {"jsonrpc":"2.0","id":10,"method":"challenge","params":[]}
11:41:51	received:	{"jsonrpc":"2.0","id":10,"result":{"token":"5e37f020"}}
11:41:55	command:	/send \ {"jsonrpc":"2.0","id":1,"method":"challenge","params":[]}
11:41:55	sent:	 {"jsonrpc":"2.0","id":1,"method":"challenge","params":[]}
11:41:55	received:	{"jsonrpc":"2.0","id":1,"result":{"token":"5e37f020"}}
11:42:06	command:	/send \ {"jsonrpc":"2.0","id":0,"method":"challenge","params":[]}
11:42:06	sent:	 {"jsonrpc":"2.0","id":0,"method":"challenge","params":[]}
11:42:06	received:	{"jsonrpc":"2.0","id":0,"result":{"token":"5e37f020"}}
```

***3. Calcuate the sha1sum number.***

eg: token=419d4e39, password=admin
```javascript
var sha = new jsSHA("SHA-1", "TEXT");
var pwhash = new jsSHA("SHA-1", "TEXT"); 
pwhash.update("admin");
sha.update("419d4e39");
sha.update(pwhash.getHash("HEX"));
console.log(sha.getHash("HEX"));
```
You will get: fa4298212339b87537e79c8dc7af94c46b93c8eb 

***4. Login***

user admin login,  fa4298212339b87537e79c8dc7af94c46b93c8eb is the password
```sh
{"jsonrpc":"2.0","id":15,"method":"login","params":["admin","fa4298212339b87537e79c8dc7af94c46b93c8eb"]}
```
received
```sh
{"jsonrpc":"2.0","id":15,"result":{"success":"55330f975ee72dad8e0743468e63afcf"}}
```

***5. List all the API***
```sh
{"jsonrpc":"2.0","id":2,"method":"list","params":["55330f975ee72dad8e0743468e63afcf","*"]}
```
received
```sh
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "/file": {
            "write": []
        },
        "/juci/ddns": {
            "providers": []
        },
        "/juci/dhcp": {
            "ipv6leases": [],
            "ipv4leases": []
        },
        "/juci/dropbear": {
            "get_public_keys": [],
            "add_public_key": [],
            "remove_public_key": []
        },
        "/juci/ethernet": {
            "adapters": []
        },
        "/juci/ethernet.modems": {
            "list4g": [],
            "list": []
        },
        "/juci/firewall.dmz": {
            "excluded_ports": []
        },
        "/juci/macdb": {
            "lookup": []
        },
        "/juci/minidlna": {
            "status": [],
            "autocomplete": [],
            "folder_tree": []
        },
        "/juci/network": {
            "protocols": [],
            "nat_table": [],
            "clients": [],
            "nameservers": [],
            "load": [],
            "services": []
        },
        "/juci/network.status": {
            "ipv6routes": [],
            "ipv6neigh": [],
            "ipv4routes": [],
            "arp": []
        },
        "/juci/rewifi": {
            "connect": [],
            "scan": []
        },
        "/juci/samba": {
            "autocomplete": [],
            "folder_tree": []
        },
        "/juci/swconfig": {
            "status": []
        },
        "/juci/system": {
            "defaultreset": [],
            "log": [],
            "info": [],
            "filesystems": [],
            "reboot": []
        },
        "/juci/system.conf": {
            "backup": [],
            "clean": [],
            "restore": [],
            "features": []
        },
        "/juci/system.logs": {
            "download": []
        },
        "/juci/system.process": {
            "list": []
        },
        "/juci/system.service": {
            "status": [],
            "stop": [],
            "list": [],
            "start": [],
            "reload": [],
            "enable": [],
            "disable": []
        },
        "/juci/system.time": {
            "set": [],
            "timediff": [],
            "zonelist": [],
            "get": []
        },
        "/juci/system.upgrade": {
            "online": [],
            "check": [],
            "test": [],
            "start": [],
            "clean": []
        },
        "/juci/system.user": {
            "listusers": [],
            "setpassword": []
        },
        "/juci/ui": {
            "menu": []
        },
        "/juci/upnpd": {
            "ports": []
        },
        "/juci/usb": {
            "list": []
        },
        "/juci/wireless": {
            "caps": [],
            "countrylist": [],
            "clients": [],
            "scan": [],
            "txpowerlist": [],
            "htmodelist": [],
            "freqlist": [],
            "devices": []
        },
        "/network.interface": {
            "dump": []
        },
        "/network.wireless": {
            "status": []
        },
        "/session": {
            "access": []
        },
        "/system": {
            "info": [],
            "board": []
        },
        "/test": {
            "echo": []
        },
        "/uci": {
            "delete": [],
            "set": [],
            "configs": [],
            "add": [],
            "get": []
        }
    }
}
```

***6. Call***

eg: wifi scan
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "method": "call",
    "params": [
        "55330f975ee72dad8e0743468e63afcf",
        "/juci/rewifi",
        "scan",
        {"device":"ra0"}
    ]
}
```
received
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "result": {
        "results": [
            {
                "ssid": "Xiaomi_Youth",
                "channel": "2",
                "bssid": "f0:b4:29:53:e4:15",
                "siganl": "99",
                "security": "WPA2PSK"
            },
            {
                "ssid": "ChinaNet-Z5C4",
                "channel": "2",
                "bssid": "f4:9e:ef:65:77:4f",
                "siganl": "39",
                "security": "WPA1PSKWPA2PSK"
            },
            {
                "ssid": "BeagleBone050003",
                "channel": "3",
                "bssid": "88:c2:55:89:01:d7",
                "siganl": "86",
                "security": "NONE"
            },
            {
                "ssid": "STU-EE",
                "channel": "3",
                "bssid": "30:5a:3a:c9:16:d8",
                "siganl": "60",
                "security": "WPA2PSK"
            },
            {
                "ssid": "SEEED-BDG",
                "channel": "8",
                "bssid": "74:ea:3a:78:cf:0e",
                "siganl": "52",
                "security": "WPA2PSK"
            },
            {
                "ssid": "LinkIt_Smart_7688_1D91C7",
                "channel": "9",
                "bssid": "9c:65:f9:1d:91:c7",
                "siganl": "100",
                "security": "NONE"
            },
            {
                "ssid": "se.VPN",
                "channel": "11",
                "bssid": "d4:ee:07:3f:cf:92",
                "siganl": "100",
                "security": "WPA1PSKWPA2PSK"
            }
        ]
    }
}
```
wifi connect
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "method": "call",
    "params": [
        "55330f975ee72dad8e0743468e63afcf",
        "/juci/rewifi",
        "connect",
        {
              "apname":"ra0","
              "staname":"apcli0",
              "ssid":"se.VPN",
              "passwd":"123456789",
              "channel":"11",
              "security":"WPA1PSKWPA2PSK/AES",
              "bssid":"d4:ee:07:3f:cf:92"
        }
    ]
}
```
received
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "result": {
        "results": "success"
    }
}
```

If you set the wrong password, you will receive "failed", If your ssid cannt be find, you will receive "No signed".

clear wifi portal
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "method": "call",
    "params": [
        "55330f975ee72dad8e0743468e63afcf",
        "/juci/rewifi",
        "clear",
        {
            "flag": 0
        }
    ]
}
```
received
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "result": {
        "results": "done"
    }
}
```
The wifi portal is clear now. If you want to reset wifi portal , just set "flag=1".

***7. System upgrade***
You need check whether has updated version.
```sh
	{"jsonrpc": "2.0","id": 20,"method":"call","params": ["ac99b0053ac9c40a4df82ce8e7c61b1a","/system","check",{}] }
```
you will receive four cases.

1, check failed, it means your network cannt visit amazon web service.

```sh
	{"jsonrpc":"2.0","id":12,"result":{"results":[[],{"status":"error","current_version":"v0.9.99","latest_version":""}]}}
```

2,no update, It means you firmware is latest or you skip this version

```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "result": {
        "results": [
            [],
            {
                "status": "skiped",
                "current_version": "v0.9.99",
                "latest_version": "v1.0.00"
            }
        ]
    }
}
```

3,latest is available, you can update this version or skip it.
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "result": {
        "results": [
            {
                "md5sum": "f11d83432f3238ed12d8106eeea782fb",
                "changelog": [
                    "1,sfdasfasdfasfd",
                    "2,fasdfasdfasdfasdf",
                    "3,fasfdasdfasdfasfdasd",
                    "4,fasfasfssfasfa"
                ],
                "latest_version": "v1.0.00"
            },
            {
                "status": "ok",
                "current_version": "v0.9.99"
            }
        ]
    }
}
```
4, checking, you need check  again
```sh
	{"jsonrpc":"2.0","id":12,"result":{"results":[[],{"status":"checking","current_version":"v0.9.99","latest_version":""}]}}
```

You also can check  the current firmware .
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "method": "call",
    "params": [
        "e3651b124b0bd44ff62ececc9b38f00c",
        "/system",
        "board",
        {}
    ]
}
```
received

```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "result": {
        "hostname": "mylinkit",
        "release": {
            "distribution": "OpenWrt",
            "revision": "v0.9.99",
            "version": "Chaos Calmer",
            "codename": "chaos_calmer",
            "target": "ramips/mt7688",
            "description": "OpenWrt Chaos Calmer 15.05"
        },
        "model": "Seeed ReSpeaker v1 7688",
        "kernel": "3.18.23",
        "system": "MediaTek MT7688 ver:1 eco:2"
    }
}
```
The revision is current firmware version.check the last firmware version.
```sh
cat https://s3-us-west-2.amazonaws.com/respeaker.io/firmware/version.json

{
    "jsonrpc": "2.0",
    "id": 99,
    "result": {
        "version":"v0.9.99",
        "md5sum":"f11d83432f3238ed12d8106eeea782fb"
    }
}
```

second, check the skip number.
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "method": "call",
    "params": [
        "b8018af55c0fac524cd4d0c3c0e5bc44",
        "/system",
        "getskip",
        {}
    ]
}
```
received

```sh
{"jsonrpc":"2.0","id":12,"result":{"results":"1"}}
```
If you get results=0, You can update this version. You get other number , you should calculate the skip firmwire version.
If you want to set the skip number, You should call 

```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "method": "call",
    "params": [
        "e3651b124b0bd44ff62ececc9b38f00c",
        "/system",
        "setskip",
        {
            "value": "2"
        }
    ]
}
```
received

```sh
{"jsonrpc":"2.0","id":12,"result":{"results":"done"}}
```
third, download the firmware.

```sh
{"jsonrpc": "2.0","id": 12,"method":"call","params": ["c3c300b63884de7e08b9fef327531045","/system","download",{}] }
```
received
```
{"jsonrpc":"2.0","id":12,"result":{"results":"done"}}
```
If you want check the download process. you can call
```sh
{
    "jsonrpc": "2.0",
    "id": 21,
    "method": "call",
    "params": [
        "b8018af55c0fac524cd4d0c3c0e5bc44",
        "/system",
        "progress",
        {}
    ]
}
```
you will receive three cases.
1, you will receive download progress, and the full is 100

```sh
{"jsonrpc":"2.0","id":12,"result":{"results":[{"progress":"92","status":"downloading"}]}}
```

2, download is 100, and md5sum is right

```sh
{"jsonrpc":"2.0","id":12,"result":{"results":[{"progress":"100","status":"ok"}]}}
```

3, download error, or md5sum is wrong

```sh
{"jsonrpc":"2.0","id":12,"result":{"results":[{"progress":"100","status":"error"}]}}
```
The results number is the upgrading status, the full download process is 100, and the next is system uprade. But the system is offline. you need wait the board online.

fourth, upgrade the system.
```sh
{
    "jsonrpc": "2.0",
    "id": 12,
    "method": "call",
    "params": [
        "b8018af55c0fac524cd4d0c3c0e5bc44",
        "/system",
        "upgrade",
        {}
    ]
}
```
received

```sh
{"jsonrpc":"2.0","id":12,"result":{"results":"done"}}
```

the board is offline soon. you need wait board online

