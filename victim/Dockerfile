FROM jrei/systemd-ubuntu:22.04


# Use the official Ubuntu 22.04 image as the base image (this does not have systemd and journald)
#FROM ubuntu:22.04

# Set environment variables to avoid interactive prompts during installation
ENV DEBIAN_FRONTEND=noninteractive

# Update the package list 
RUN apt-get update 

# Install required dependencies
RUN apt-get install -y \
    curl \
    gnupg \
    apt-transport-https \
    lsb-release \
    less \
    iputils-ping \
    nano 
#    && rm -rf /var/lib/apt/lists/*

# Add the Wazuh GPG key and repository
RUN curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor > /usr/share/keyrings/wazuh-keyring.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/wazuh-keyring.gpg] https://packages.wazuh.com/4.x/apt/ stable main" > /etc/apt/sources.list.d/wazuh.list

# Install the Wazuh agent version 4.13.1
RUN apt-get update && apt-get install -y wazuh-agent=4.13.1-1 \
    && rm -rf /var/lib/apt/lists/*

# Configure the Wazuh agent to connect to the Wazuh manager
#RUN sed -i 's/MANAGER_IP/wazuh.manager/' /var/ossec/etc/ossec.conf

# Copy the custom ossec.conf file to the Wazuh agent configuration directory
COPY ossec.conf /var/ossec/etc/ossec.conf

RUN apt-get update 

# Install useful software
RUN apt-get update && apt-get install -y  openssh-server 



# Expose the Wazuh agent port (if needed)
# EXPOSE 1514/udp

# Start the Wazuh agent service and keep the container running
CMD ["/bin/bash", "-c", "/var/ossec/bin/wazuh-control start ; tail -f /var/ossec/logs/ossec.log"]