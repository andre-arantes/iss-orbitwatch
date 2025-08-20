## ISS - OrbitWatch

Real-time tracking of the International Space Station (ISS) using AWS Lambda, RabbitMQ, and a Data Lake, visualized on an interactive world map developed

Overview

ISS-OrbitLive fetches real-time location data of the ISS from the Open Notify API and processes it using a serverless AWS Lambda function. The data is queued via RabbitMQ (or Amazon MQ), stored in an S3-based Data Lake, and visualized on a dynamic world map using Leaflet.js. This project showcases a modern cloud architecture for real-time data processing and visualization.
