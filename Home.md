// location.h
#pragma once
#include <string>

class Location {
public:
    Location() = default;
    virtual ~Location() = default;

    // Factory method to create an instance based on input format
    static Location* create(const std::string& lat, const std::string& lon);

    // Calls the convert function implemented by derived classes
    void performConversion() { convert(); }

protected:
    // Abstract convert method to be implemented by derived classes
    virtual void convert() = 0;

    // Static function to check if the input is in DMS format by looking for "°" symbol
    static bool isDMSFormat(const std::string& coordinate);
};

class LocationDD : public Location {
public:
    LocationDD(const std::string& lat, const std::string& lon);

protected:
    void convert() override;

private:
    std::string latitude, longitude;
    std::string decimalToDMS(double decimal, const std::string& positive, const std::string& negative);
};

class LocationDMS : public Location {
public:
    LocationDMS(const std::string& lat, const std::string& lon);

protected:
    void convert() override;

private:
    std::string latitude, longitude;
    double dmsToDecimal(const std::string& dms);
}; // location.cpp
#include "location.h"
#include <iostream>
#include <regex>
#include <cmath>

// Factory method to create an instance based on input format
Location* Location::create(const std::string& lat, const std::string& lon) {
    if (isDMSFormat(lat) && isDMSFormat(lon)) {
        return new LocationDMS(lat, lon);
    } else {
        return new LocationDD(lat, lon);
    }
}

// Static function to check if the input is in DMS format by looking for "°" symbol
bool Location::isDMSFormat(const std::string& coordinate) {
    return coordinate.find("°") != std::string::npos;
}

// LocationDD constructor
LocationDD::LocationDD(const std::string& lat, const std::string& lon) : latitude(lat), longitude(lon) {}

// Convert DD to DMS
void LocationDD::convert() {
    std::cout << "Converting Decimal Degrees to DMS..." << std::endl;
    std::string latDMS = decimalToDMS(std::stod(latitude), "N", "S");
    std::string lonDMS = decimalToDMS(std::stod(longitude), "E", "W");

    std::cout << "Converted Latitude: " << latDMS << "\n";
    std::cout << "Converted Longitude: " << lonDMS << "\n";
}

// Helper function to convert decimal degrees to DMS format
std::string LocationDD::decimalToDMS(double decimal, const std::string& positive, const std::string& negative) {
    int degrees = static_cast<int>(decimal);
    double fractionalPart = std::abs(decimal - degrees);
    int minutes = static_cast<int>(fractionalPart * 60);
    double seconds = (fractionalPart * 60 - minutes) * 60;

    std::string direction = (decimal >= 0) ? positive : negative;
    return std::to_string(std::abs(degrees)) + "° " + std::to_string(minutes) + "' " +
           std::to_string(seconds) + "\" " + direction;
}

// LocationDMS constructor
LocationDMS::LocationDMS(const std::string& lat, const std::string& lon) : latitude(lat), longitude(lon) {}

// Convert DMS to DD
void LocationDMS::convert() {
    std::cout << "Converting DMS to Decimal Degrees..." << std::endl;
    double latDecimal = dmsToDecimal(latitude);
    double lonDecimal = dmsToDecimal(longitude);

    std::cout << "Converted Latitude: " << latDecimal << "\n";
    std::cout << "Converted Longitude: " << lonDecimal << "\n";
}

// Helper function to convert DMS to decimal degrees
double LocationDMS::dmsToDecimal(const std::string& dms) {
    size_t degPos = dms.find('°');
    size_t minPos = dms.find('\'');
    size_t secPos = dms.find('\"');
    double degrees = std::stod(dms.substr(0, degPos));
    double minutes = std::stod(dms.substr(degPos + 1, minPos - degPos - 1));
    double seconds = std::stod(dms.substr(minPos + 1, secPos - minPos - 1));

    // Determine if the direction is negative
    if (dms.find("S") != std::string::npos || dms.find("W") != std::string::npos) {
        degrees = -degrees;
    }
    return degrees + (minutes / 60.0) + (seconds / 3600.0);
}

