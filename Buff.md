#include <iostream>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <cstring>
#include </Users/vivekjoshi/Downloads/Account/c_library_v2/minimal/mavlink.h>

// Secret key for signing
const uint8_t SECRET_KEY[32] = {
    0x01, 0x23, 0x45, 0x67, 0x89, 0xAB, 0xCD, 0xEF,
    0xFE, 0xDC, 0xBA, 0x98, 0x76, 0x54, 0x32, 0x10,
    0x10, 0x32, 0x54, 0x76, 0x98, 0xBA, 0xDC, 0xFE,
    0xEF, 0xCD, 0xAB, 0x89, 0x67, 0x45, 0x23, 0x01
};

void process_mavlink_message(const mavlink_message_t& message);
void setup_mavlink_signing(mavlink_signing_t& signing, mavlink_status_t& status);

// Configure the server to accept unsigned COMMAND_LONG messages but require signing for HEARTBEAT
bool accept_unsigned_callback(const mavlink_status_t *status, uint32_t msgId) {
    return msgId == MAVLINK_MSG_ID_COMMAND_LONG;  // Allow COMMAND_LONG to be unsigned
}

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

    // Initialize MAVLink signing
    mavlink_signing_t signing;
    mavlink_status_t *status = mavlink_get_channel_status(MAVLINK_COMM_0);
    setup_mavlink_signing(signing, *status);

    while (true) {
        char buffer[2048];
        sockaddr_in clientAddress;
        socklen_t clientAddrLen = sizeof(clientAddress);
        int bytesReceived = recvfrom(serverSocket, buffer, sizeof(buffer), 0,
                                     (struct sockaddr*)&clientAddress, &clientAddrLen);

        if (bytesReceived > 0) {
            mavlink_message_t message;
            mavlink_status_t mav_status;

            for (int i = 0; i < bytesReceived; ++i) {
                if (mavlink_parse_char(MAVLINK_COMM_0, buffer[i], &message, &mav_status)) {
                    process_mavlink_message(message);
                }
            }
        }
    }

    close(serverSocket);
    return 0;
}

void setup_mavlink_signing(mavlink_signing_t& signing, mavlink_status_t& status) {
    memset(&signing, 0, sizeof(signing));
    memcpy(signing.secret_key, SECRET_KEY, sizeof(SECRET_KEY));
    signing.timestamp = 0;
    signing.flags = MAVLINK_SIGNING_FLAG_SIGN_OUTGOING;
    signing.accept_unsigned_callback = accept_unsigned_callback;
    status.signing = &signing;
}

void process_mavlink_message(const mavlink_message_t& message) {
    if (message.msgid == MAVLINK_MSG_ID_HEARTBEAT) {
        mavlink_heartbeat_t heartbeat;
        mavlink_msg_heartbeat_decode(&message, &heartbeat);
        std::cout << "Received signed HEARTBEAT from system: " << (int)message.sysid
                  << ", component: " << (int)message.compid << std::endl;
    } else if (message.msgid == MAVLINK_MSG_ID_COMMAND_LONG) {
        mavlink_command_long_t command;
        mavlink_msg_command_long_decode(&message, &command);

        if (command.command == MAV_CMD_NAV_WAYPOINT) {
            std::cout << "Received COMMAND_LONG (NAV_WAYPOINT), target: " << (int)command.target_system
                      << ", target component: " << (int)command.target_component << std::endl;
        }
    } else {
        std::cout << "Received message with ID: " << message.msgid << std::endl;
    }
}
#include <iostream>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <cstring>
#include <arpa/inet.h>
#include </Users/vivekjoshi/Downloads/Account/c_library_v2/minimal/mavlink.h>

const uint8_t SECRET_KEY[32] = {
    0x01, 0x23, 0x45, 0x67, 0x89, 0xAB, 0xCD, 0xEF,
    0xFE, 0xDC, 0xBA, 0x98, 0x76, 0x54, 0x32, 0x10,
    0x10, 0x32, 0x54, 0x76, 0x98, 0xBA, 0xDC, 0xFE,
    0xEF, 0xCD, 0xAB, 0x89, 0x67, 0x45, 0x23, 0x01
};

void send_heartbeat(int socket_fd, sockaddr_in& serverAddress);
void send_nav_waypoint_command(int socket_fd, sockaddr_in& serverAddress);
void setup_mavlink_signing(mavlink_signing_t& signing, mavlink_status_t& status);

int main() {
    int clientSocket = socket(AF_INET, SOCK_DGRAM, 0);
    if (clientSocket < 0) {
        std::cerr << "Socket creation error" << std::endl;
        return -1;
    }

    sockaddr_in serverAddress;
    if (inet_pton(AF_INET, "127.0.0.1", &serverAddress.sin_addr) <= 0) {
        std::cerr << "Invalid address/ Address not supported" << std::endl;
        return -1;
    }
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_port = htons(8080);

    // Initialize MAVLink signing
    mavlink_signing_t signing;
    mavlink_status_t *status = mavlink_get_channel_status(MAVLINK_COMM_0);
    setup_mavlink_signing(signing, *status);

    while (true) {
        send_heartbeat(clientSocket, serverAddress);
        send_nav_waypoint_command(clientSocket, serverAddress);
        sleep(1);
    }

    close(clientSocket);
    return 0;
}

void setup_mavlink_signing(mavlink_signing_t& signing, mavlink_status_t& status) {
    memset(&signing, 0, sizeof(signing));
    memcpy(signing.secret_key, SECRET_KEY, sizeof(SECRET_KEY));
    signing.timestamp = 0;
    signing.flags = MAVLINK_SIGNING_FLAG_SIGN_OUTGOING;
    status.signing = &signing;
}

void send_heartbeat(int socket_fd, sockaddr_in& serverAddress) {
    mavlink_message_t message;
    uint8_t buffer[MAVLINK_MAX_PACKET_LEN];

    mavlink_msg_heartbeat_pack(1, MAV_COMP_ID_AUTOPILOT1, &message, MAV_TYPE_QUADROTOR,
                               MAV_AUTOPILOT_GENERIC, 0, 0, MAV_STATE_ACTIVE);
    int len = mavlink_msg_to_send_buffer(buffer, &message);
    int ret = sendto(socket_fd, buffer, len, 0, (struct sockaddr*)&serverAddress, sizeof(serverAddress));

    if (ret == len) {
        std::cout << "Sent signed HEARTBEAT message" << std::endl;
    } else {
        std::cerr << "Failed to send HEARTBEAT: " << strerror(errno) << std::endl;
    }
}

void send_nav_waypoint_command(int socket_fd, sockaddr_in& serverAddress) {
    mavlink_message_t message;
    uint8_t buffer[MAVLINK_MAX_PACKET_LEN];

    mavlink_msg_command_long_pack(1, MAV_COMP_ID_AUTOPILOT1, &message, 1, MAV_COMP_ID_ALL,
                                  MAV_CMD_NAV_WAYPOINT, 1, 0, 0, 0, 0, 0, 0, 0);
    int len = mavlink_msg_to_send_buffer(buffer,
    mavlink_msg_command_long_pack(
        1, MAV_COMP_ID_AUTOPILOT1, &message,
        1,  // Target system ID
        MAV_COMP_ID_AUTOPILOT1,  // Target component ID
        MAV_CMD_NAV_WAYPOINT,    // Command type
        0,  // Confirmation
        0.0, 0.0, 0.0,           // Params 1-3 (unused here)
        0.0, 0.0,                // Params 4-5 (latitude, longitude for waypoint)
        10.0,                    // Param 6 (altitude)
        0.0                      // Param 7 (unused here)
    );

    int len = mavlink_msg_to_send_buffer(buffer, &message);
    int ret = sendto(socket_fd, buffer, len, 0, (struct sockaddr*)&serverAddress, sizeof(serverAddress));

    if (ret == len) {
        std::cout << "Sent signed COMMAND_LONG (NAV_WAYPOINT) message" << std::endl;
    } else {
        std::cerr << "Failed to send COMMAND_LONG: " << strerror(errno) << std::endl;
    }
}
