# Maven

## Fedora Linux 44 (Server Edition)

At the time of writing this note, the most recent Maven version was v3.9.11.

To install the newest version v3.10.0, follow this procedure:

1. Download the official version binary: [apache-maven-3.10.0-bin.tar.gz]
2. Unpack the binary to `/opt` directory:
   ```shell
   sudo tar -xzf apache-maven-3.10.0-bin.tar.gz -C /opt
   ```
3. Create a link:
   ```shell
   sudo ln -sfn /opt/apache-maven-3.10.0 /opt/maven
   ```
4. Update the `.bash_profile`:
   ```shell
   # Maven
   export MAVEN_HOME=/opt/maven
   export PATH="$MAVEN_HOME/bin:$PATH"
   ```
5. Logout, login and check version:
   ```shell
   mvn --version
   ```
6. Expected output:
   ```text
   Apache Maven 3.10.0 (c43a36b8d67be7e0805a411bc0898af1a51f5472)
   Maven home: /opt/maven
   ```

[apache-maven-3.10.0-bin.tar.gz]: https://dlcdn.apache.org/maven/maven-3/3.10.0/binaries/apache-maven-3.10.0-bin.tar.gz
