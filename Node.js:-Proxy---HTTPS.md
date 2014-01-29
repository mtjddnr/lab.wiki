```
var https = require('https'),
    fs = require("fs"),
    crypto = require("crypto");
var httpProxy = require('http-proxy');


function getCredentialsContext(cer){
	return crypto.createCredentials({
	  	key:	fs.readFileSync('certs/' + cer + '.key'),
	  	cert:	fs.readFileSync('certs/' + cer + '.crt'),
	  	ca:		fs.readFileSync('certs/' + cer + '.ca-bundle')
	}).context;
}

var certs = {
	"mini.smoon.kr":  getCredentialsContext("mini_smoon_kr"),
  	"sub.smoon.kr": getCredentialsContext("sub_smoon_kr"),
  	"research.smoon.kr": getCredentialsContext("research_smoon_kr")
};
var defaultCer = "mini_smoon_kr";

var options = {
	https: {
		SNICallback: function(hostname){
			return certs[hostname];
		},
		cert: fs.readFileSync('certs/' + defaultCer + '.crt'),
		key: fs.readFileSync('certs/' + defaultCer + '.key'),
		ca: fs.readFileSync('certs/' + defaultCer + '.ca-bundle')
	},
	hostnameOnly: true,
	router: {
		'mini.smoon.kr':  '127.0.0.1:8011',
		'sub.smoon.kr': '127.0.0.1:8012',
		'research.smoon.kr': '127.0.0.1:8013'
	}
};
httpProxy.createServer(options).listen(8000);
```
