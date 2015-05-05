Include the following line in /etc/ssh/sshd_config to speed up slow ssh logins

    UseDNS no

### Download data from the European Genome-phenome Archive (EGA) using download streaming agent

https://www.ebi.ac.uk/ega/about/your_EGA_account/download_streaming_client

Download software

    wget https://www.ebi.ac.uk/ega/sites/ebi.ac.uk.ega/files/documents/EGA_download_client_0.9.9.zip
    unzip EGA_download_client_0.9.9.zip

See datasets we are allowed to download

    java -jar EgaDemoClient.jar -p <email> <pwd> -ld

List files in dataset

    java -jar EgaDemoClient.jar -p <email> <pwd> -lfd <EGADxxxxxxxx>

Request download of dataset

    java -jar EgaDemoClient.jar -p <email> <pwd> -rfd <EGADxxxxxxxx> -re test -label <label>

Download dataset

    java -jar EgaDemoClient.jar -p <email> <pwd> -path <target_directory> -dr <label>