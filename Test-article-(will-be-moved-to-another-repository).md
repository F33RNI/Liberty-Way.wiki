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
* [1. Flight to waypoints](#1-flight-to-waypoints)

-----------

## 0. How it works
Система состоит из двух частей:

- Дрона

![Liberty-X](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/liberty-x_side_cutout_2_small.png "Liberty-X")

- И платформы, или подвижной (на автомобиле), или статичной (на постамате)

![Platform](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/platform_side_transparent.png "Platform")

Порядок действий выглядит так:
- В начале, дрон с посылкой находится далеко от платформы. По сотовой связи или другому радиоканалу, ему отправляются GPS координаты платформы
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

## 1. Flight to waypoints
`if (number_used_sats < 8)digitalWrite(STM32_board_LED, !digitalRead(STM32_board_LED));                //Change the LED on the STM32 to indicate GPS reception.
		else digitalWrite(STM32_board_LED, LOW);                                                              //Turn the LED on the STM solid on (LED function is inverted). Check the STM32 schematic.
		gps_watchdog_timer = millis();                                                                        //Reset the GPS watch dog tmer.
		new_gps_data_available = 0;                                                                           //Reset the new_gps_data_available variable.

		if (flight_mode >= 3 && waypoint_set == 0) {                                                          //If the flight mode is 3 (GPS hold) and no waypoints are set.
			waypoint_set = 1;                                                                                   //Indicate that the waypoints are set.
			l_lat_waypoint = l_lat_gps;                                                                         //Remember the current latitude as GPS hold waypoint.
			l_lon_waypoint = l_lon_gps;                                                                         //Remember the current longitude as GPS hold waypoint.
		}

		if (flight_mode >= 3 && waypoint_set == 1) {                                                          //If the GPS hold mode and the waypoints are stored.
		  //GPS stick move adjustments
			if (flight_mode == 3 && takeoff_detected == 1) {
				if (!latitude_north) {
					l_lat_gps_float_adjust += 0.0015 * (((channel_2 - 1500) * cos(gps_man_adjust_heading * 0.017453)) + ((channel_1 - 1500) * cos((gps_man_adjust_heading - 90) * 0.017453))); //South correction
				}
				else {
					l_lat_gps_float_adjust -= 0.0015 * (((channel_2 - 1500) * cos(gps_man_adjust_heading * 0.017453)) + ((channel_1 - 1500) * cos((gps_man_adjust_heading - 90) * 0.017453))); //North correction
				}

				if (!longiude_east) {
					l_lon_gps_float_adjust -= (0.0015 * (((channel_1 - 1500) * cos(gps_man_adjust_heading * 0.017453)) + ((channel_2 - 1500) * cos((gps_man_adjust_heading + 90) * 0.017453)))) / cos(((float)l_lat_gps / 1000000.0) * 0.017453); //West correction
				}

				else {
					l_lon_gps_float_adjust += (0.0015 * (((channel_1 - 1500) * cos(gps_man_adjust_heading * 0.017453)) + ((channel_2 - 1500) * cos((gps_man_adjust_heading + 90) * 0.017453)))) / cos(((float)l_lat_gps / 1000000.0) * 0.017453); //East correction
				}
			}

			if (l_lat_gps_float_adjust > 1) {
				l_lat_waypoint++;
				l_lat_gps_float_adjust--;
			}
			if (l_lat_gps_float_adjust < -1) {
				l_lat_waypoint--;
				l_lat_gps_float_adjust++;
			}

			if (l_lon_gps_float_adjust > 1) {
				l_lon_waypoint++;
				l_lon_gps_float_adjust--;
			}
			if (l_lon_gps_float_adjust < -1) {
				l_lon_waypoint--;
				l_lon_gps_float_adjust++;
			}

			gps_lon_error = l_lon_waypoint - l_lon_gps;                                                         //Calculate the latitude error between waypoint and actual position.
			gps_lat_error = l_lat_gps - l_lat_waypoint;                                                         //Calculate the longitude error between waypoint and actual position.

			gps_lat_total_avarage -= gps_lat_rotating_mem[gps_rotating_mem_location];                         //Subtract the current memory position to make room for the new value.
			gps_lat_rotating_mem[gps_rotating_mem_location] = gps_lat_error - gps_lat_error_previous;          //Calculate the new change between the actual pressure and the previous measurement.
			gps_lat_total_avarage += gps_lat_rotating_mem[gps_rotating_mem_location];                         //Add the new value to the long term avarage value.

			gps_lon_total_avarage -= gps_lon_rotating_mem[gps_rotating_mem_location];                         //Subtract the current memory position to make room for the new value.
			gps_lon_rotating_mem[gps_rotating_mem_location] = gps_lon_error - gps_lon_error_previous;          //Calculate the new change between the actual pressure and the previous measurement.
			gps_lon_total_avarage += gps_lon_rotating_mem[gps_rotating_mem_location];                         //Add the new value to the long term avarage value.
			gps_rotating_mem_location++;                                                                        //Increase the rotating memory location.
			if (gps_rotating_mem_location == 35) gps_rotating_mem_location = 0;                                //Start at 0 when the memory location 35 is reached.

			gps_lat_error_previous = gps_lat_error;                                                             //Remember the error for the next loop.
			gps_lon_error_previous = gps_lon_error;                                                             //Remember the error for the next loop.

			//Calculate the GPS pitch and roll correction as if the nose of the multicopter is facing north.
			//The Proportional part = (float)gps_lat_error * gps_p_gain.
			//The Derivative part = (float)gps_lat_total_avarage * gps_d_gain.
			gps_pitch_adjust_north = (float)gps_lat_error * gps_p_gain + (float)gps_lat_total_avarage * gps_d_gain;
			gps_roll_adjust_north = (float)gps_lon_error * gps_p_gain + (float)gps_lon_total_avarage * gps_d_gain;

			if (!latitude_north)gps_pitch_adjust_north *= -1;                                                   //Invert the pitch adjustmet because the quadcopter is flying south of the equator.
			if (!longiude_east)gps_roll_adjust_north *= -1;                                                     //Invert the roll adjustmet because the quadcopter is flying west of the prime meridian.

			//Because the correction is calculated as if the nose was facing north, we need to convert it for the current heading.
			gps_roll_adjust = ((float)gps_roll_adjust_north * cos(angle_yaw * 0.017453)) + ((float)gps_pitch_adjust_north * cos((angle_yaw - 90) * 0.017453));
			gps_pitch_adjust = ((float)gps_pitch_adjust_north * cos(angle_yaw * 0.017453)) + ((float)gps_roll_adjust_north * cos((angle_yaw + 90) * 0.017453));

			//Limit the maximum correction to 300. This way we still have full controll with the pitch and roll stick on the transmitter.
			if (gps_roll_adjust > 300) gps_roll_adjust = 300;
			if (gps_roll_adjust < -300) gps_roll_adjust = -300;
			if (gps_pitch_adjust > 300) gps_pitch_adjust = 300;
			if (gps_pitch_adjust < -300) gps_pitch_adjust = -300;`