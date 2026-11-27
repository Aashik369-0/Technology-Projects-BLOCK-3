# Observing Network Traffic on Rapsberry Pi

## Task 1 --- Install tcpdump

Run:

    sudo apt install tcpdump

### Screenshot

<img width="1920" height="1200" alt="20261127_151357_grim" src="https://github.com/user-attachments/assets/3ababf0f-1220-4928-b3cd-3ca4b9dcbfe8" />

------------------------------------------------------------------------

## Task 2 --- Capture Network Traffic

Run:

    sudo tcpdump

Let the capture run for about 20 seconds.

### Screenshot

<img width="1920" height="1200" alt="20261127_152322_grim" src="https://github.com/user-attachments/assets/c0b11e9a-0106-454e-978a-3f2bad8bfc9c" />


### Questions

1.  What types of traffic do you observe?
2.  = i observed different types of network traffic,including TCP,ARP and STP.
3.  Can you identify IP addresses?
4.  Yes, I can identify several ip adresses in the captured traffic,such as 10.248.172.147,10.248.172.135 and 10.248.172.3
5.  Do you see DNS queries?
6.  =Yes, I can see DNS-realted activity, including PTR records. Thesse are used to find domain names associated with IP adresses

### Reflection

Explain what network monitoring can reveal about system activity.

------------------------------------------------------------------------

## Task 3 --- Security Discussion

### Questions

1.  Could sensitive information appear in network traffic?
  =yes, sensitive information such as usernames,password and personal details could appear in network traffic especially when communication is not encrypted.

3.  Why is HTTPS important for protecting communications?
   =HTTPS encrypts the communication between a user and a website.It helps protect sensitive information from being read or accessed by unauthorised people.

### Reflection

Describe what you learned about network visibility and security.
=I learned that network visibility helps us understand how devices communicatate and identify possible security risks.I also learned that encryption,such as HTTPS,is important for protecting information and keeping online communication secure.
