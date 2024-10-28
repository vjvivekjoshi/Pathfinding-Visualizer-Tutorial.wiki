
#pragma once
#include <string>

class Location {
protected:
    std::string latitude;
    std::string longitude;

    Location(const std::string& lat, const std::string& lon) : latitude(lat), longitude(lon) {}

public:
    virtual ~Location() {}

    // Factory method to create a Location instance
    static Location* create(const std::string& lat, const std::string& lon);
};

#pragma once
#include "location.h"

class LocationDD : public Location {
private:
    std::string decimalToDMS(double decimal, const std::string& positive, const std::string& negative);

public:
    LocationDD(const std::string& lat, const std::string& lon);
};

#include "locationDd.h"
#include <iostream>
#include <cmath>

LocationDD::LocationDD(const std::string& lat, const std::string& lon) : Location(lat, lon) {
    input();
    convert();
}

void LocationDD::input() {
    std::cout << "Input is in Decimal Degrees format: " << latitude << ", " << longitude << std::endl;
}

void LocationDD::convert() {
    std::cout << "Converting Decimal Degrees to DMS..." << std::endl;

    std::string latDMS = decimalToDMS(std::stod(latitude), "N", "S");
    std::string lonDMS = decimalToDMS(std::stod(longitude), "E", "W");

    std::cout << "Converted Latitude: " << latDMS << "\n";
    std::cout << "Converted Longitude: " << lonDMS << "\n";
}

std::string LocationDD::decimalToDMS(double decimal, const std::string& positive, const std::string& negative) {
    int degrees = static_cast<int>(decimal);
    double fractionalPart = std::abs(decimal - degrees);
    int minutes = static_cast<int>(fractionalPart * 60);
    double seconds = (fractionalPart * 60 - minutes) * 60;

    std::string result = std::to_string(std::abs(degrees)) + "° " + std::to_string(minutes) + "' " + std::to_string(seconds) + "\" " + (decimal >= 0 ? positive : negative);
    return result;
}

#pragma once
#include "location.h"

class LocationDMS : public Location {
private:
    double dmsToDecimal(const std::string& dms);

public:
    LocationDMS(const std::string& lat, const std::string& lon);
};

#include "locationDms.h"
#include <iostream>
#include <sstream>
#include <cmath>

LocationDMS::LocationDMS(const std::string& lat, const std::string& lon) : Location(lat, lon) {
    input();
    convert();
}

void LocationDMS::input() {
    std::cout << "Input is in DMS format: " << latitude << ", " << longitude << std::endl;
}

void LocationDMS::convert() {
    std::cout << "Converting DMS to Decimal Degrees..." << std::endl;

    double latDecimal = dmsToDecimal(latitude);
    double lonDecimal = dmsToDecimal(longitude);

    std::cout << "Converted Latitude: " << latDecimal << "\n";
    std::cout << "Converted Longitude: " << lonDecimal << "\n";
}

double LocationDMS::dmsToDecimal(const std::string& dms) {
    int degrees, minutes;
    double seconds;
    char direction;

    std::istringstream iss(dms);
    iss >> degrees >> direction >> minutes >> direction >> seconds >> direction;

    double decimal = degrees + (minutes / 60.0) + (seconds / 3600.0);
    if (direction == 'S' || direction == 'W') {
        decimal = -decimal;
    }

    return decimal;
} #include "location.h"
#include "locationDd.h"
#include "locationDms.h"
#include <iostream>
#include <regex>
#include <cstdlib>

Location* Location::create(const std::string& lat, const std::string& lon) {
    std::regex dmsPattern(R"(^\d+°\d+'(\d+(\.\d+)?\")?[NSWE]?$)");
    std::regex decimalPattern(R"(^-?\d+(\.\d+)?$)");

    bool isLatDMS = std::regex_match(lat, dmsPattern);
    bool isLonDMS = std::regex_match(lon, dmsPattern);
    bool isLatDecimal = std::regex_match(lat, decimalPattern);
    bool isLonDecimal = std::regex_match(lon, decimalPattern);

    if (isLatDMS && isLonDMS) {
        return new LocationDMS(lat, lon);
    } else if (isLatDecimal && isLonDecimal) {
        return new LocationDD(lat, lon);
    } else {
        std::cerr << "Invalid format. Please enter valid DMS or Decimal values." << std::endl;
        std::exit(1);
    }
    return nullptr;
}
#include <iostream>
#include "location.h"

int main(int argc, char* argv[]) {
    if (argc != 3) {
        std::cerr << "Usage: " << argv[0] << " <latitude> <longitude>" << std::endl;
        return 1;
    }

    std::string latitude = argv[1];
    std::string longitude = argv[2];

    Location* location = Location::create(latitude, longitude);

    delete location;
    return 0;
}
