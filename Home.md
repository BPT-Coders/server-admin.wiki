Welcome to the server-admin wiki!

## Внедрение в ОС
Для обеспечения работы системы необходимо внести правку в файл /etc/rc.local, приведя его к следующему виду:

    #!/bin/sh -e
    # Настройка iptables
    bash /home/server-admin/server-admin.bpt.loc/public_html/forInstall/panic.sh
    
    # Запуск демона для web интерфейса
    php -f /home/server-admin/server-admin.bpt.loc/public_html/forInstall/daemon.php & 
    
    exit 0
