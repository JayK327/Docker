FROM fedora:latest
RUN dnf install -y httpd

RUN echo "ServerName localhost" >> /etc/httpd/conf/httpd.conf

COPY webserver.tar.gz /var/www/html/
CMD ["-D", "FOREGROUND"]

ENTRYPOINT ["/usr/sbin/httpd"]
EXPOSE 80