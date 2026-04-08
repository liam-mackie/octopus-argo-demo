FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html

CMD ["/bin/sh", "-c", "if [ -n \"$BG_COLOR\" ]; then sed -i \"s/{{BG_COLOR}}/$BG_COLOR/g\" /usr/share/nginx/html/index.html; fi && nginx -g 'daemon off;'"]
