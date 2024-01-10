# Question 1

What is Mirai?

<details>
  <summary>Answer</summary>

  ```
  Mirai is malware that targets devices running the Linux OS, such as personal routers and IP cameras, and turns them into bots.
  ```
</details>

# Question 2

Who was the first to identify the malware?

<details>
  <summary>Answer</summary>

  ```
  A White Hat malware research group called MalwareMustDie
  ```
</details>

# Question 3

What kind of attack was it?

<details>
  <summary>Answer</summary>

  ```
  Multiple Distributed Denial of Service attack. 
  ```
</details>

# Question 4

When did the attack take place?

<details>
  <summary>Answer</summary>

  ```
  October 21, 2016
  ```
</details>

# Question 5

Who was the target?

<details>
  <summary>Answer</summary>

  ```
  Dyn, a major DNS provider responsible for the DNS of Netflix, Reddit, GitHub, Twitter, Airbnb, and others.
  ```
</details>

# Question 6

How does Mirai work?

<details>
  <summary>Answer</summary>

  ```
  Mirai scans the web for IPs of IoT devices and uses default credentials from a list of 60 common devices. If it successfully connects, it infects the devices and turns them into bots that perform the same steps. The malware does not interrupt the device's functionality, except for causing increased bandwidth usage.
  ```
</details>

# Question 7

How can the Mirai malware be mitigated?

<details>
  <summary>Answer</summary>

  ```
  The Mirai malware exploited the public’s naivity and worked through default credentials used in IoT devices. Therefore, mitigation could have been as simple as changing the default credentials of devices with management interfaces that could connect to the network.
  ```
</details>

# Question 8

Are there any mutations or variations of Mirai?

<details>
  <summary>Answer</summary>

  ```
  Satori exploited a zero-day in Huawei routers.
Okiru targeted ARC processors.
Masuta/PureMasute used a D-Link router to achive RCA on IoT devices.
OMG turned IoT devices into proxy servers.
Wicked targeted Netgear routers and closed circuit camera DVRs.
And there were many more such cases. 
  ```
</details>