# Lab

## Remove your static route from rw01

> [!NOTE]
rw01 has a bit too much information about our internal DMZ network.  Specifically, rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ

### Before

<img width="477" height="69" alt="image" src="https://github.com/user-attachments/assets/abd4910a-63be-4bbb-b80f-4852fef5313c" />

### After

```bash
sudo ip route del 172.16.50.0/29 via 10.0.17.118
```

<img width="475" height="57" alt="image" src="https://github.com/user-attachments/assets/b0471700-7b0e-4952-b3ae-31e3f60c3e90" />

