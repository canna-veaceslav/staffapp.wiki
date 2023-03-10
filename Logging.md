Logs configured using application.properties The file is created in a specific directory. The next day, the previous logs are archived. Customized template for logos in the console and in the text file. It is also possible to set the log level for different modules.

    #logging settings
    logging.file.name=D:/IntherLC/logs/staffapp/staffapp.log
    logging.pattern.console=%d{dd-MM-yyyy HH:mm:ss} %highlight(%-5level) - %highlight(%msg%n)
    logging.pattern.file= %d{dd-MM-yyyy HH:mm:ss} %-5level [%thread] %logger{36} - %msg%n
    logging.level.root=INFO
    logging.level.org.springframework=INFO
    logging.level.org.springframework.web=INFO
    logging.level.org.springframework.web.filter.CommonsRequestLoggingFilter=DEBUG
    logging.level.org.hibernate=ERROR

