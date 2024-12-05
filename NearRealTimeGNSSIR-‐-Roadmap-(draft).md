## Q1 - Initial Development Phase

### Data Acquisition
* Integrate BKG Ntrip Client (BNC) for real-time GNSS data retrieval, storing RINEX files in a designated directory.
  * Develop functionality to periodically check the user-selected directory for new files once the analysis process starts, and concatenate existing and new data to continuously update the analysis.
> Note: Initially, the BKG Ntrip Client (BNC) can be used separately without being embedded in the software package. Functionality to directly configure data settings within NearRealTimeGNSSIR may be added in later stages. 
* Develop scripts to automatically download ultra-rapid satellite ephemeris products containing predicted satellite coordinates for analysis days, as RINEX files will already be retrieved and stored using BNC.
* Develop a standard point positioning (SPP) module to estimate the approximate station position, which will be used if the user does not provide any position information. Alternatively, approximate station positions can be directly retrieved from data provider databases (if legally permissible).

### Data Overview
* Visualize the data stream based on satellite selection. This will provide an overview or visual interpretation of the data without producing direct outputs. A satellite selection module will be implemented, and the plots will be updated as new data arrives. HTML or relevant Python libraries can be used for an interactive graphical user interface.

### Basic GNSS-IR Analysis
* Develop functions to process signal-to-noise ratio (SNR) data.
* Implement initial reflector height calculation.
* Create utility functions for basic mathematical operations and data preprocessing.

### Testing & Documentation
* Write unit tests for data loading, preprocessing, and basic analysis.
* Start writing user documentation for initial modules.


## Q2 - Expansion and Optimization

### Enhanced Analysis Capabilities
* Implement algorithms for extracting environmental parameters such as sea level, snow depth, and soil moisture.
* Add support for Lomb-Scargle periodogram analysis to identify dominant frequency components in SNR data.
* Improve accuracy and performance of reflector height estimation.
### Real-Time Processing
* Plan and begin integrating real-time data streaming options directly within the software.
* Develop a real-time data visualization tool for SNR and reflector height trends.
### Documentation & Community Engagement
* Expand documentation with detailed examples and a step-by-step user guide.
* Engage with the GNSS-IR community for feedback and potential collaboration.


## Q3 - Modularity and Scalability

### Modular Design
* Refactor codebase to ensure each feature is implemented as an independent module.
* Add support for plugin-based architecture for easy addition of new features.
* Create well-defined APIs for key modules to improve interoperability.
### Scalability Enhancements
* Optimize code to efficiently handle multiple GNSS stations in parallel.
* Introduce asynchrony and parallel processing where applicable to improve performance.
### Visualization Improvements
* Implement advanced visualization features for GNSS-IR data, including interactive charts and geographic overlays.


## Q4 - Testing, Deployment, and Community Contributions

### Comprehensive Testing
* Conduct integration testing for all modules and identify performance bottlenecks.
* Increase test coverage to cover edge cases and error handling.
### Deployment
* Prepare deployment scripts and package software for easy installation.
* Write a setup.py for pip installation and prepare Docker images for deployment.
### Community Involvement
* Invite contributions from the community by preparing a detailed contribution guide.
* Organize a workshop or webinar to introduce the software and demonstrate its capabilities.


## Long-Term Goals

### Full Real-Time Integration
* Complete integration of real-time data processing and analysis.
* Implement predictive models using machine learning for environmental parameter estimation.
### Cross-Platform Availability
* Develop a web-based or mobile application for accessing GNSS-IR data analysis results.
### Advanced Modeling and Machine Learning
* Apply machine learning models for better estimation and trend prediction.
* Enhance accuracy using data fusion techniques (e.g., combining GNSS-IR with other remote sensing data).