# From our email

### Pan 
The challenges for horizontal scaling an web app usually are storage and session management.

Depends on where is your K8S, you can get different storage solution. In order to share the course contents, you need a storage type supports ReadWriteMany so that multiple pods can mount it with read/write. There are a few options on the list, but most likely you need to spin up your own service if you are using GCP, AWS or on premise. If webwork supports object storage such as S3, then we can simplify the storage requirement.

You can put /opt/webwork/courses on PV/PVC. You can also put OPL (/opt/webwork/libraries/webwork-open-problem-library) on PV/PVC so that you can update it individually but you have to manually download it.

It is good that webwork uses keys in URL and session in database. So we don't need to worry about session management.

I have been wanting to move our instances for a long time, but we have some challenges here at UBC. We use shibboleth for authentication. Shib requires a mod in apache and a shibd process running. I don't like put multiple process in the same container, so I need to spend some time to see how shibd works in a clustered environment. Also we use R integration, I'm not sure how R scales.

### Tani
