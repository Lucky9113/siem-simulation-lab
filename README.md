SIEM-Based Incident Response Simulation Lab
This project demonstrates a fully functional, containerized lab environment for simulating and detecting cyberattacks using an ELK Stack (Elasticsearch, Logstash, Kibana) as a SIEM.

It includes a simulated "victim" machine, automated log collection, and a custom detection rule for an SSH brute-force attack. The repository also contains a detailed incident response playbook for handling such an event.

---

## 🚀 Features

- **Containerized Lab:** Uses Docker and Docker Compose for easy setup and teardown.
- **SIEM Stack:** Deploys Elasticsearch and Kibana for log aggregation and analysis.
- **Log Collection:** Uses Filebeat on the victim machine to forward critical security logs.
- **Custom Detection Rule:** A pre-configured detection concept in Kibana for identifying SSH brute-force attacks.
- **Professional Documentation:** Includes a comprehensive IR playbook detailing the response process from detection to recovery.

---

## 🛠️ How to Run This Lab

**Prerequisites:** Docker and Docker Compose must be installed.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
    cd your-repo-name
    ```

2.  **Launch the lab environment:**
    ```bash
    docker-compose up -d
    ```

3.  **Access Kibana:** Open your browser and navigate to `http://localhost:5601`.

4.  **Simulate the Attack:**
    - Get the victim container's IP: `docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' victim`
    - Run a brute-force attack (e.g., `ssh someuser@[VICTIM_IP]` with wrong passwords).

5.  **Detect in Kibana:**
    - Navigate to the **Discover** tab and search for the attack logs using the KQL query: `process.name : sshd and message : "Failed password"`
    - [**ADD A SCREENSHOT OF YOUR KIBANA DASHBOARD HERE**]

---

##  Incident Response Playbook

This project includes a detailed playbook for responding to the simulated SSH brute-force attack. See the full document here: [Brute_Force_Playbook.md](./Brute_Force_Playbook.md).

