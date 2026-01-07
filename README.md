# experimental-weather-station
Implementation of a simple experimental weather station.

This example shows how to implement a simple experimental weather station using three well-known and widely used sensors: the DHT11, the BMP180, and the GUVA-S12SD.
Starting with the DHT11, which is responsible for collecting data on temperature and humidity, the BMP180 is responsible for reading atmospheric pressure values, and the GUVA-S12SD reads UV values.

This data is sent to the ThingSpeak platform where it is displayed on a dashboard and updated every minute.
