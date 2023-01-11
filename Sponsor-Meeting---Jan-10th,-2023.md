# Meeting Summary

## Performance

- How accurate counter need to be, how much error (miss count, over count, etc.) can be tolerate 
  - Number of vehicles
  - Type of vehicles
- Hard real time or soft real time
- 

---

## User Experience

- Usable by someone who has little or no tech background
- Amount of maintenance
  - Change of WiFi
  - Camera Alignment
  - System cleaning up (cache, temp file, etc.)
  - Software update
    - APIs
    - ...

---

## WiFi Related Issues

- Current setup require username and password to be hard coded in the code base
- Additional configurations if WiFi protected access is other than WPA2.
  - Example, WPA2-PEAP require more information other than username and password
- Alternative WiFi connection such as Ethernet

---

## Camera related issues

- Camera is knocked out of alignment
- That weather affect visibility of camera can directly impact the recognition of the algorithm, i.e., operating environment and condition

---

## Database

### Database Choice

- Thing to consider
  - Pricing
  - Organization discount
  - Size
  - How easy to interface with the system

---

### Uploading

- Frequency of uploading the data
- Local caching (require regular cleanup to prevent bloating the system)

---

### Data format

```
Camera Name |    Date    |  Time   | Vehicle Type  | Direction |
------------|------------|---------|---------------|-----------|
  Camera_1  | 10/11/2023 | 2:30 pm |    Pick-up	   |   South   |
  Camera_2  | 10/11/2023 | 4:30 pm |   School bus  |   North   |
```

---

## Additional features

- Mobile App
  - Android Only - Feasible given the time and technical background the team has
  - Cross-platform - (Ideally web app, React Native with JavaScript might be the easiest among all other framework like Flutter)
- Provide potential video for anonymous / unrecognized vehicles for further data analysis 