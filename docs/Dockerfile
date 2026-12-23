FROM lucas42/lucos_navbar:2.3.2 as navbar
FROM httpd:2.4.72-alpine
ARG VERSION
ENV VERSION=$VERSION

RUN echo "Include conf/vhost.conf" >> /usr/local/apache2/conf/httpd.conf
COPY vhost.conf /usr/local/apache2/conf/
COPY web/ /usr/local/apache2/web
COPY --from=navbar lucos_navbar.js /usr/local/apache2/web/