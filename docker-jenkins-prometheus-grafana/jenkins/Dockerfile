FROM alpine:latest

RUN apk add --no-cache openjdk11-jre curl

ENV JENKINS_HOME /var/jenkins_home
RUN mkdir -p $JENKINS_HOME && chown -R 1000:1000 $JENKINS_HOME

RUN curl -fsSL https://get.jenkins.io/war-stable/latest/jenkins.war -o /usr/share/jenkins/jenkins.war

USER 1000

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/usr/share/jenkins/jenkins.war"]