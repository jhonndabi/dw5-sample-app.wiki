### Section 5.1.1

##### 1) It’s well-known that no web page is complete without a cat image. Using the command in Listing 5.4, arrange to download the kitten pic shown in Figure 5.3.8

```
curl -OL cdn.learnenough.com/kitten.jpg                                                                                   │
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current                                                                                              │
                                 Dload  Upload   Total   Spent    Left  Speed                                                                                                │
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0                                                                                               │
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0                                                                                               │
100  138k  100  138k    0     0  56945      0  0:00:02  0:00:02 --:--:--  106k 
```

##### 2) Using the mv command, move kitten.jpg to the correct asset directory for images (Section 5.2.1).

`mv kitten.jpg app/assets/images`

##### 3) Using image_tag, add kitten.jpg to the Home page, as shown in Figure 5.4.

```
<%= image_tag("kitten.jpg", alt: "Kitten") %>
```

### Section 5.1.2

##### 1)


