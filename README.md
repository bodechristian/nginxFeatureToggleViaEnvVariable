# NGINX

Simple project to use a feature toggle (from environment variables) to choose between which proxy_pass should be used.

    Workflow
        Set environment variable. (generally in docker but for local like 'export NEWSITE="true"'
        run script -> creates .conf from the .template
        reload nginx (.\nginx.exe -s reload)

The -on-main script uses the template-main/ file to create the nginx.conf directly. 
The -on-templates script approach creates a conf.d/variables.conf that should be included in the nginx.conf (include conf.d/variables.conf; or include conf.d/*.conf;) 

Then by changing the environment variable "NEWSITE" from true to false will change which site is actually called behind /websiteurl

## Script

[The script](https://github.com/nginx/docker-nginx/blob/master/entrypoint/20-envsubst-on-templates.sh) is included in the official nginx docker image. \
The -on-main script just changed the folder paths to directly create the nginx.conf in the required folder. 
Also, the scripts in this project changed the folder structure to work with nginx-windows folder structure - not linux.

## Required Folder Structure (normally on linux)
    etc/nginx/
    ├── templates/
    │   └── variables.conf.template
    ├── conf.d/
    │   └── variables.conf
    └── nginx.conf

## Testing
Obviously for testing you would need to actually create 2 different servers. \
This project used the localhost ports default http://127.0.0.1:3000; and true http://127.0.0.1:8080; \
Change them to wherever they need to go.
