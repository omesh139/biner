FROM ubuntu:22.04

# Install Java
RUN apt-get update && apt-get install -y default-jdk

# Set working directory inside container
WORKDIR /home/jovyan

# Copy repo contents
COPY . .

# Compile Java program
RUN javac Hello.java

# Run it by default
CMD ["java", "Hello"]
