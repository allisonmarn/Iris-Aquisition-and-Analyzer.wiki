``````# Install Eclipse Java IDE and plugins

1. Install Eclipse IDE for Java: [https://www.eclipse.org/downloads/packages/](https://www.eclipse.org/downloads/packages/)
2. In Eclipse, Navigate to "Help" > "Install New Software" > "Work with", Select "--All Available Sites--"
3. In the window below, select "General Purpose Tools", and then the select the subcategory "e(fx)clipse - IDE". CLick "Next", agree to the terms, and "Finish"

# Install Gradle
Gradle is a tool for automated testing. Follow the instructions for your computer on [this page](https://docs.gradle.org/current/userguide/installation.html). Test that it's installed with `gradle -v`.

# Download and open this project

1. Clone this GitHub repository [https://github.com/allisonmarn/Iris-Aquisition-and-Analyzer/](https://github.com/allisonmarn/Iris-Aquisition-and-Analyzer/)
2. Open Project in Eclipse: "File" > "Open Projects from File System" > Select Iris-Acquisition-and-Analyzer folder

# Building with Gradle
Make sure your JAVA_HOME variable is set to your java directory. You can build the project with gradle using the following commands:
gradlew build (MacOS)
gradlew.bat build (Windows)
This will also run all of the tests. The raw result of the tests can be found in build/test-results, and an html report of the tests can be found in /build/reports (as specified in build.gradle).

To run specific tests: 

gradle test --tests <test class name> (MacOS)

gradle.bat test --tests <test class name> (windows)

