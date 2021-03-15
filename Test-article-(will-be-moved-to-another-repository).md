# Autonomous Multirotor Landing System (AMLS)

![Logo](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/logo_book.png "Logo")

## The goal: Automatically land a drone on a platform in motion

### AMLS Article
In this Article we will describe AMLS project, namely, AMLS Optical stabilization, GPS holding, GPS following, Grapling system and Weather protection system. Plus we will make clear how it works and how it's done!

### Our main GitHub repository:
https://github.com/XxOinvizioNxX/Liberty-Way

-----------

## Table of contents
* [0. How it works?](#how-it-works)
* [1. Flight to waypoints](#flight-to-waypoints)

-----------

## 0. How it works
Система состоит из двух частей:

- Дрона
- ![Liberty-X](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/liberty-x_side_cutout_2_small.png "Liberty-X")

- И платформы, или подвижной (на автомобиле), или статичной (на постамате)
- ![Platform](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/platform_side_transparent.png "Platform")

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
Система состоит из двух частей: