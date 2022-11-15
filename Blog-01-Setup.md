IP Address:

10.0.5.7 - Blog01

10.0.5.6 - DNS

10.0.5.2 - Default Gateway

Steps:

`Use nmtui to set the ip addresses` 

`Make the reverse records in the DNS in the server manager (AAA Records)`

`Join the Domain `

<img width="623" alt="Screen Shot 2022-11-14 at 9 07 05 PM" src="https://user-images.githubusercontent.com/90567442/201808902-f0dac99e-d0fa-4471-b765-a40fb4051ced.png">

<img width="680" alt="Screen Shot 2022-11-14 at 9 08 10 PM" src="https://user-images.githubusercontent.com/90567442/201809003-8f9bcadf-8a90-47ee-a4f0-df9913bea1b5.png">

Check AD02 to see if the blog02 was added correctly

<img width="647" alt="Screen Shot 2022-11-14 at 9 10 44 PM" src="https://user-images.githubusercontent.com/90567442/201809404-34dd8048-ca31-496c-a40d-7048a5e8e31e.png">


`Setting up the Apache Server`

- Command: "sudo yum install httpd"

<img width="501" alt="Screen Shot 2022-11-14 at 8 31 46 PM" src="https://user-images.githubusercontent.com/90567442/201804566-59e5572f-42c4-4d0b-ad94-f62be567b377.png">

<img width="625" alt="Screen Shot 2022-11-14 at 8 33 21 PM" src="https://user-images.githubusercontent.com/90567442/201804715-c132bed2-a626-46d7-b17f-feafb08f8066.png">

Use systemctl to enable and start httpd.

Maybe test by going on blog01 and typing http://blog01-janelle


`Adding the content management system`

sudo yum install -y php

<img width="762" alt="Screen Shot 2022-11-14 at 9 32 02 PM" src="https://user-images.githubusercontent.com/90567442/201812134-ad939636-8d17-4347-9342-861d6db6d6db.png">

![image](https://user-images.githubusercontent.com/90567442/201817911-99b0e1f6-d433-47d3-8a24-3e9b98ff293d.png)

Link: https://www.youtube.com/watch?v=gFcRtGhblP0  Start watching the video at minute 6
