Using configuration files in Spring boot is trivial - just add application.yml (or application.properties) file to src/main/resources. Let’s try to do it and change the port used by the application.

@Profiles

@ConditionalOnProperty

@Value 

Specifying the profile is easy - just add program argument to run configuration (the same can be done from command line): --spring.profiles.active=dev
in Run/Debug Configurations