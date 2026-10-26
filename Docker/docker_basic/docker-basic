FROM ubuntu:latest

#Setup Working Directory
WORKDIR /app

#Copy Content
COPY . /app

#Install Dependencies
RUN apt-get update && apt-get install -y python3 python3-pip

#SET ENV VARIABLES
ENV NAME World

#CMD
CMD ["python3", "app.py"]
