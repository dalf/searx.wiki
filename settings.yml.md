New format proposal : 
```yaml
general:
	debug: true
server:
	port: 8888
	base_url: False # Set custom base_url. Possible values: False or "https://your.custom.host/location/"
	secret_key: "ultrasecret"  # change this!
	image_proxy : False # Proxying image results through searx
ui:
	themes_path : "" # Custom ui themes path - leave it blank if you didn't change
	default_theme : oscar # ui theme
	default_locale : "" # Default interface locale - leave blank to detect from browser information or use codes from the 'locales' config
	max_length_description: 1000
outgoing:
	useragent_suffix : "" # suffix of searx_useragent, could contain informations like an email address to the administrator
	proxies:
	       http : http://localhost:3128
	       https: http://localhost:3128
        dns:
                - 8.8.8.8
                - 8.8.4.4
	source_ips:
		- 1.1.1.1
		- 1.1.1.2
```