FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html robots.txt sitemap.xml /usr/share/nginx/html/
COPY assets/ /usr/share/nginx/html/assets/
COPY panel/ /usr/share/nginx/html/panel/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
