#### [Spring Tool Suite (STS)](https://spring.io/guides/gs/sts) [4-4.18.0.RELEASE win32.x86_64](https://download.springsource.com/release/STS4/4.18.0.RELEASE/dist/e4.27/spring-tool-suite-4-4.18.0.RELEASE-e4.27.0-win32.win32.x86_64.self-extracting.jar) to extract the jar contents and to view the STS IDE `java -jar spring-tool-suite.jar`.


> Primevideo [Video Streaming](https://www.primevideotech.com/video-streaming/scaling-up-the-prime-video-audio-video-monitoring-service-and-reducing-costs-by-90) <sup>[Youtube](https://www.youtube.com/watch?v=9JPYCOpeDnY&ab_channel=TechPrimers)</sup>

Scaling up the Prime Video audio/video monitoring service and reducing costs by 90%
The move from a distributed microservices architecture to a monolith application helped achieve higher scale, resilience, and reduce costs.

| distributed microservices architecture | monolith application |
| :-- | :-- |
| ![image](https://user-images.githubusercontent.com/17373064/236663046-ee7365cc-74d5-4eed-a7ae-a970ac802c8b.png) |  ![image](https://user-images.githubusercontent.com/17373064/236663054-0b0afd69-1339-49dc-b9a2-8afa7aa6e9cd.png) |

----

#### [Lombok](https://projectlombok.org/setup/eclipse) is a library that facilitates many tedious tasks and reduces Java source code verbosity. Of course, we usually want to be able to use the library in an IDE, which requires additional setup.

[Spring Tools Suite (STS)](https://spring.io/tools)

Open `STS.ini` or `SpringToolSuie4.ini` Configuration file and the `-javaagent=lombook-.1.18.26.jar`.

```
-- {vmargs details}
    -javaagent:C:\softwares\sts-4.12.0.RELEASE\lombok.jar
```

If not working: 

Double-click lombok.jar (downloadable from this site, or from your maven repository; it's the same jar). This starts the eclipse installer which will find eclipse (and eclipse variants as listed above), and offers to install lombok into these eclipse installations. The same tool can also uninstall lombok:

![image](https://github.com/Yash-777/MyWorld/assets/17373064/5981538a-d745-4595-8f05-0b9842ce14f1)

You can check if your eclipse installation is lombok-enabled in eclipse's about dialog. The lombok version will be listed at the end of the copyright text:

![image](https://github.com/Yash-777/MyWorld/assets/17373064/fdf36534-bc06-40c0-be79-3d9fd13022e2)


-----


