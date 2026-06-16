# Oniolife-Increasing-Shelf-Life-of-Onions
An IoT-based smart storage system that uses ESP32, DHT22, and MQ135 sensors to monitor temperature, humidity, and onion spoilage. The system controls fans, heaters, and UV lights automatically while sending SMS alerts through a GSM module when spoilage is detected, helping extend onion shelf life and reduce losses.

The Onion Shelf-Life Monitoring System is an IoT-based smart storage solution designed to enhance the quality and storage life of onions by continuously monitoring environmental conditions and detecting spoilage at an early stage. The system uses an ESP32 microcontroller as the central controller to collect data from sensors and automatically control storage conditions.

A DHT22 temperature and humidity sensor monitors the storage environment in real time, and the measured values are displayed on an LCD display. To prevent onion spoilage, MQ135 gas sensors are installed rack-wise to detect gases released by rotten onions. When spoilage is detected, the system identifies the affected rack and sends an SMS alert through a GSM module to the owner or workers, enabling immediate corrective action.

The storage chamber is equipped with a UV light for continuous disinfection, DC motor fans for regular air circulation beneath the racks, exhaust fans to remove excess heat and humidity, and a room heater to maintain the minimum required temperature during cold conditions. These automated controls help maintain optimal storage conditions, reduce post-harvest losses, and improve onion shelf life.

**Key Features**
🌡️ Real-time Temperature Monitoring using DHT22
💧 Real-time Humidity Monitoring
📟 LCD Display for environmental parameters
🧪 MQ135 Gas Sensor for spoilage detection
📱 GSM-based SMS Alerts for spoiled onion identification
🗂️ Rack-wise monitoring and fault localization
💡 UV Light for continuous disinfection
🌬️ DC Motor Fans for air circulation
🌀 Exhaust Fans for temperature regulation
🔥 Automatic Heater Control for low-temperature conditions
📡 ESP32-based IoT automation and control

**Applications**
Onion Storage Warehouses
Agricultural Cold Storage Facilities
Smart Farming Systems
Post-Harvest Management
Food Storage and Preservation

**Objective**
To minimize onion spoilage, extend shelf life, improve storage efficiency, and provide real-time monitoring and automated environmental control through IoT technology.
