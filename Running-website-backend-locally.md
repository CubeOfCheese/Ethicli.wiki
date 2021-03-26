From the Backend directory
1. `mvn clean`
2. `mvn spring-boot:run`


Linda wrote a cool bash script:
```
#!/bin/bash

cd
cd Path/To/Backend
export GOOGLE_APPLICATION_CREDENTIALS="/Full/Path/To/GOOGLE_APPLICATION_CREDENTIALS/file.json"
mvn spring-boot:run
open http://127.0.0.1:8080/
```