FROM alpine:latest

# Instalación de proftpd (--no-cache evita guardar la base de datos de apk en la imagen)
RUN apk update && apk add --no-cache proftpd

# Usuario ftpuser sin shell interactiva y con contraseña (solo para pruebas)
RUN adduser -D -h /home/ftpuser -s /bin/false ftpuser && \
    echo "ftpuser:ftpuser" | chpasswd && \
    chown -R ftpuser:ftpuser /home/ftpuser

# Carpetas que necesita proftpd en Alpine
RUN mkdir -p /run/proftpd /var/run/proftpd /var/log/proftpd && \
    chmod 755 /run/proftpd /var/run/proftpd

# Configuración (aun así se puede bindear otra en tiempo de ejecución)
COPY ./ftp/conf/proftpd.conf /etc/proftpd/proftpd.conf

EXPOSE 21
EXPOSE 21000-21010

# Proceso principal del contenedor: proftpd en primer plano
CMD ["proftpd", "-n"]
