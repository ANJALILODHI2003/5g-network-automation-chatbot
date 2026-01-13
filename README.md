📡 5G Network Automation Chatbot Project
Team Members:

Aayushi Singh (202251001)
Priyanka Dhurvey (202251104)
Tisha Yadav (202251144)
Anjali Lodhi (202252306) Video Presentation Link: https://drive.google.com/file/d/1erVVrMgyry-t4bi7yo31BreAH609pkPL/view?usp=sharing The project titled "Development of an AI-Powered Chatbot for 5G Network Automation" aims to simplify and automate the configuration of 5G network components like gNBs, UEs, and monitoring tools. Using AI and natural language processing, the chatbot will interpret user inputs and generate YAML configuration files, reducing manual effort and errors.The Mistral model used will further enhance the chatbot’s language understanding capabilities.
Key integrations include Prometheus, HuggingFace Model, UERANSIM, and Grafana for real-time validation and monitoring.

"Deploy 2 gNBs and 5 UEs with monitoring."

It then:

Parses the input using Hugging Face model (mistral)
Generates a config.yaml file
Deploys gNBs and UEs via UERANSIM
Exports metrics to Prometheus
Visualizes data in Grafana
🧩 Components
FastAPI chatbot backend
UERANSIM – 5G simulation for gNBs and UEs
Prometheus – for metrics collection
Node Exporter – with textfile_collector for exposing gNB/UE counts
Grafana – for visualization dashboards
Hugging Face MODEL – for NLP parsing of instructions
✅ Requirements
Install:

Python 3.8+
UERANSIM
Prometheus
Grafana
Node Exporter
yq for YAML parsing

Group Repo  -- https://github.com/aayushi-0407/5g_automation_chatbot?tab=readme-ov-file
