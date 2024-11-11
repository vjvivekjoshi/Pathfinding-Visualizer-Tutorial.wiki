<?xml version="1.0"?>
<mavlink>
    <!-- Define a new message -->
    <message id="200" name="CUSTOM_DATA">
        <field type="uint8_t" name="target_system">Target system</field>
        <field type="uint8_t" name="target_component">Target component</field>
        <field type="float" name="custom_value">A custom floating-point value</field>
    </message>

    <!-- Define a new command -->
    <enum name="MAV_CMD">
        <entry value="3000" name="CUSTOM_COMMAND">
            <description>Custom command to trigger specific behavior</description>
            <param index="1" label="Parameter 1">Custom parameter</param>
            <param index="2" label="Parameter 2">Custom parameter</param>
        </entry>
    </enum>
</mavlink>


mavgen.py --lang=C --output=path/to/output path/to/custom.xml

#include <iostream>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <cstring>
#include </path/to/your/mavlink/custom/mavlink.h>

void send_custom_data(int socket_fd, sockaddr_in& serverAddress);
void send_custom_command(int socket_fd, sockaddr_in& serverAddress);

int main() {
    int clientSocket = socket(AF_INET, SOCK_DGRAM, 0);
    if (clientSocket < 0) {
        std::cerr << "Socket creation error" << std::endl;
        return -1;
    }

    sockaddr_in serverAddress;
    inet_pton(AF_INET, "127.0.0.1", &serverAddress.sin_addr);
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_port = htons(8080);

    while (true) {
        send_custom_data(clientSocket, serverAddress);
        send_custom_command(clientSocket, serverAddress);
        sleep(1);
    }

    close(clientSocket);
    return 0;
}

void send_custom_data(int socket_fd, sockaddr_in& serverAddress) {
    mavlink_message_t message;
    uint8_t buffer[MAVLINK_MAX_PACKET_LEN];

    mavlink_msg_custom_data_pack(1, MAV_COMP_ID_AUTOPILOT1, &message, 1, MAV_COMP_ID_AUTOPILOT1, 42.0);
    int len = mavlink_msg_to_send_buffer(buffer, &message);

    sendto(socket_fd, buffer, len, 0, (struct sockaddr*)&serverAddress, sizeof(serverAddress));
    std::cout << "Sent CUSTOM_DATA message with custom_value = 42.0" << std::endl;
}

void send_custom_command(int socket_fd, sockaddr_in& serverAddress) {
    mavlink_message_t message;
    uint8_t buffer[MAVLINK_MAX_PACKET_LEN];

    // Send a custom command with parameters
    mavlink_msg_command_long_pack(1, MAV_COMP_ID_AUTOPILOT1, &message, 
                                  1, MAV_COMP_ID_ALL, 3000, // Command ID for CUSTOM_COMMAND
                                  0, // Confirmation
                                  10.0, 20.0, 0, 0, 0, 0, 0); // Custom parameters for command

    int len = mavlink_msg_to_send_buffer(buffer, &message);
    sendto(socket_fd, buffer, len, 0, (struct sockaddr*)&serverAddress, sizeof(serverAddress));
    std::cout << "Sent CUSTOM_COMMAND with params 10.0, 20.0" << std::endl;
}




#include <iostream>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <cstring>
#include </path/to/your/mavlink/custom/mavlink.h>

void process_mavlink_message(const mavlink_message_t& message);

int main() {
    int serverSocket = socket(AF_INET, SOCK_DGRAM, 0);
    if (serverSocket < 0) {
        std::cerr << "Socket creation error" << std::endl;
        return -1;
    }

    sockaddr_in serverAddress;
    serverAddress.sin_addr.s_addr = INADDR_ANY;
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_port = htons(8080);

    if (bind(serverSocket, (struct sockaddr*)&serverAddress, sizeof(serverAddress)) < 0) {
        std::cerr << "Bind failed" << std::endl;
        return -1;
    }

    while (true) {
        char buffer[2048];
        sockaddr_in clientAddress;
        socklen_t clientAddrLen = sizeof(clientAddress);
        int bytesReceived = recvfrom(serverSocket, buffer, sizeof(buffer), 0,
                                     (struct sockaddr*)&clientAddress, &clientAddrLen);

        if (bytesReceived > 0) {
            mavlink_message_t message;
            mavlink_status_t status;

            for (int i = 0; i < bytesReceived; ++i) {
                if (mavlink_parse_char(MAVLINK_COMM_0, buffer[i], &message, &status)) {
                    process_mavlink_message(message);
                }
            }
        }
    }

    close(serverSocket);
    return 0;
}

void process_mavlink_message(const mavlink_message_t& message) {
    if (message.msgid == MAVLINK_MSG_ID_CUSTOM_DATA) {
        mavlink_custom_data_t custom_data;
        mavlink_msg_custom_data_decode(&message, &custom_data);
        std::cout << "Received CUSTOM_DATA with custom_value = " << custom_data.custom_value << std::endl;
    } else if (message.msgid == MAVLINK_MSG_ID_COMMAND_LONG) {
        mavlink_command_long_t cmd;
        mavlink_msg_command_long_decode(&message, &cmd);

        if (cmd.command == 3000) { // 3000 is the ID for CUSTOM_COMMAND
            std::cout << "Received CUSTOM_COMMAND with params: " 
                      << cmd.param1 << ", " << cmd.param2 << std::endl;
        }
    } else {
        std::cout << "Received message with ID: " << message.msgid << std::endl;
    }
}


