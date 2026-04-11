
<img width="350" height="350" alt="image" src="https://github.com/user-attachments/assets/e577a2dd-f7d4-45a4-b614-c372ada8617f" />


nano /etc/apt/sources.list - перед скачиванием пакетов, комментируем первую строку

nano /etc/resolf.conf - также для скачивания пакета необходимо поставить dns-сервер, ставим nameserver 8.8.8.8 (остальные комментируем).

❗ После настройки DNS-сервера на HQ-SRV, на остальных машинах надо поставить nameserver <ip-адрес HQ-SRV> ❗

❗❗КРОМЕ ISP, НА iSP RESOLV.CONF НЕ МЕНЯЕМ❗❗

❗❗❗ ДЛЯ БЫСТРОГО ВВОДА НЕ ЗАБЫВАЕМ ВОЛШЕБНУЮ КЛАВИШУ **TAB** ❗❗❗