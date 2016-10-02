Welcome to the d-billing-solution wiki!

Для решения достаточно одного компьютера.

Установим операционную систему FreeBSD. Делаем доступной ее по локальной сети и даем ей интернет. Для удобства добавляем локаль UTF8.

Добавляем строки в файл /etc/login.conf:    
rus-utf|RUS UTF-8:\
	:charset=UTF-8:\
	:lang=ru_RU.UTF-8:\
	:tc=default:

Добавляем строку в файл /boot/loader.conf:
kern.vty=vt
