# Autonomous Multirotor Landing System (AMLS)

![Logo](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/logo_book.png "Logo")

## The goal: Automatically land a drone on a platform in motion

### AMLS Article
In this Article we will describe AMLS project, namely, AMLS Optical stabilization, GPS holding, GPS following, Grapling system and Weather protection system. Plus we will make clear how it works and how it's done!

### Our main GitHub repository:
https://github.com/XxOinvizioNxX/Liberty-Way

-----------

## Table of contents
* [0. How it works?](#0-how-it-works)
* [1. GPS hold function](#1-gps-hold-function)
* [2. Flight to waypoints](#2-flight-to-waypoints)

-----------

## 0. How it works
Система состоит из двух частей:

- Дрона

![Liberty-X](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/liberty-x_side_cutout_2_small.png "Liberty-X")

- И платформы, или подвижной (на автомобиле), или статичной (на постамате)

![Platform](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/platform_side_transparent.png "Platform")

Порядок действий выглядит так:
- В начале, дрон с посылкой находится далеко от платформы. По сотовой связи или другому радиоканалу, ему отправляются GPS координаты платформы (на дроне установлен модуль Liberty-Link, способный корректировать его положение, независимо от прошивки полётного контроллера. Модуль ставится в разрыв линии от приёмника (пульта) до полётника)
- Дрон летит на эти координаты. В процессе полёта они могут обновляться (но не часто, чтобы не нагружать канал)
- Когда дрон подлетает близко к платформе, включается стабилизация по GPS. Тут уже данные передаются по ближней радиосвязи и с большой частотой, чтобы дрон успевал за платформой
- Вместе с этим, происходит снижение дрона (на платформе и дроне есть барометры). Снижение происходит до высоты 1.5-2 метра над платформой
- В момент снижения включается оптическая (прецизионная) стабилизация. Как только камера увидит метку, алгоритм "захватит" дрон
- После включения оптической стабилизации, GPS отходит на второй план и является страхующей (на случай, если что-то пойдёт не так, снова включается GPS стабилизация)
- Во время оптической стабилизации на дроне закреплена метка, которую видит камера на платформе и по ближней радиосвязи посылает на дрон корректирующие значения
- Одновременно с оптической стабилизацией включается и посадка. Этот алгоритм искусственно плавно снижает setpoint по высоте (Z) до некоторого порога
- Как только снижение достигло нужного значения, подаётся команда на платформу для активации механических захватов, которые должны поймать дрон
- После поимки дрона, происходит его обслуживание, разгрузка посылки и закрытие крыши над платформой (для защиты от неблагоприятных погодных условий)
- На этом посадка завершена!  

-----------

## 1. GPS hold function
Как уже было сказано ранее, на дроне установлен "универсальный" модуль Liberty-Link, принимающий команды с платформы и корректирующий положение дрона, вмешиваясь в сигнал с пульта управления (подробнее об этом в следующих пунктах). 
В Liberty-Link будет встроенный GPS модуль, и, соответственно, возможность поддержания положения по GPS
GPS-модуль будет использоваться из семейства UBlox (например, UBlox Neo-M8). Установлено будет 1 или 3 (для минимизации погрешности) модуля.
Модули работают по UART-интерфейсу. Настроены на частоту отправки 5 раз в секунду.
Прошивка Liberty-Link будет читать данные с модулей и вычислять координаты текущего положения
Чтение данных с модуля в буфер выглядит так:

    	// Read data from the GPS module
    	while (GPS_serial.available() && new_line_found == 0) {
    		// Stay in this loop as long as there is serial information from the GPS available.
    		char read_serial_byte = GPS_serial.read();
    		if (read_serial_byte == '$') {
    			// Clear the old data from the incomming buffer array if the new byte equals a $ character
    			for (message_counter = 0; message_counter <= 99; message_counter++) {
    				incomming_message[message_counter] = '-';
    			}
    			//Reset the message_counter variable because we want to start writing at the begin of the array.
    			message_counter = 0;
    		}
    		//If the received byte does not equal a $ character, increase the message_counter variable.
    		else if (message_counter <= 99)
    			message_counter++;
    		
    		// Write the new received byte to the new position in the incomming_message array.
    		incomming_message[message_counter] = read_serial_byte;
    
    		// Every NMEA line end with a '*'. If this character is detected the new_line_found variable is set to 1.
    		if (read_serial_byte == '*') new_line_found = 1;
    	}