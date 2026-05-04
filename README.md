# 💡 LumiCert

Sistema inteligente de monitoreo y gestión de luminarias basado en IoT.

LumiCert permite supervisar en tiempo real el consumo energético de luminarias, detectar anomalías como sobreconsumo o bajo consumo, y generar alertas automáticas para optimizar el mantenimiento y la eficiencia energética.

---

## 🚀 Características

- 📡 Recepción de datos en tiempo real mediante MQTT  
- ⚡ Monitoreo de consumo energético por luminaria  
- ⚠️ Detección automática de:
  - Sobreconsumo  
  - Bajo consumo  
  - Pérdida de energía  
- 🔔 Generación de notificaciones automáticas  
- 💾 Persistencia de datos en MongoDB  
- 📊 Visualización de datos en interfaz web (React)  
- 🌙 Automatización día/noche basada en lux  

---

## 🧱 Arquitectura del sistema

El sistema está compuesto por múltiples capas:

### 🔌 IoT (Hardware)
- ESP32  
- Sensores de corriente, voltaje y luz  
- Comunicación vía MQTT  

### 🔄 Backend lógico
- Node-RED:
  - Procesamiento de datos  
  - Validación de eventos (sobreconsumo, bajo consumo)  
  - Generación de alertas  
  - Envío de notificaciones MQTT  
  - Inserción en MongoDB  

### 🗄️ Base de datos
- MongoDB (Atlas)  

Colecciones principales:
- senso: mediciones  
- luminaria  
- sector  
- reporte  
- notificacion  

### 🌐 Frontend
- React + Vite  
- Visualización de datos en tiempo real  
- Dashboard de monitoreo  

---

## 🧠 Lógica de detección

### ⚠️ Sobreconsumo
Se genera una notificación cuando una luminaria presenta 3 mediciones consecutivas con sobreconsumo.

### ⚠️ Bajo consumo
Se genera una notificación cuando una luminaria presenta 3 mediciones consecutivas con consumo anormalmente bajo.

---

## 📌 Ejemplo de notificación

json {   "id_notificacion": "123456789",   "id_luminaria": "abc123",   "fecha": "2025-10-07T22:50:30Z",   "descripcion": "⚠️ Luminaria abc123 en sobreconsumo por mucho tiempo" } 

---

## ⚙️ Instalación

### 1. Clonar el repositorio

bash git clone https://github.com/alejandrosg124/react-lumicert.git cd react-lumicert 

### 2. Instalar dependencias

bash npm install 

### 3. Ejecutar el proyecto

bash npm run dev 

---

## 🔌 Configuración

### Variables de entorno

Crea un archivo .env:

env VITE_API_URL=your_backend_url 

---

## 📡 MQTT

El sistema utiliza MQTT para la comunicación en tiempo real:

- Broker: EMQX Cloud  
- Tópicos:
  - test → recepción de datos  
  - notificacion → envío de alertas  

---

## 🗃️ Base de datos

MongoDB Atlas es utilizado para almacenar:

- Mediciones en tiempo real  
- Eventos detectados  
- Notificaciones  
- Reportes mensuales  

---

## 🧪 Tecnologías utilizadas

- React  
- Vite  
- Node-RED  
- MQTT (EMQX)  
- MongoDB  
- ESP32  

---

## 👨‍💻 Autores

Alejandro Solarte
Daniel Sánchez Collazos
