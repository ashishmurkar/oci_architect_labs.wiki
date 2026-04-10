# Performance Monitoring & Alerting in Oracle Cloud Infrastructure

## Monitoring CPU, Memory, Storage

🖥️ CPU Monitoring

Metric:

Cpu Utilization

What to check:

> % CPU usage

> Spike patterns

> Sustained high usage (>80%)

High CPU = app load, inefficient code, or undersized instance

## Memory Monitoring

High memory = risk of:

> application crash

> swapping

> slow performance

## Storage Monitoring

> Block Volume:

> VolumeUtilization

> Instance disk usage:

Watch for:

Disk full (>85%)

High IOPS → performance bottleneck

<img width="1632" height="843" alt="image" src="https://github.com/user-attachments/assets/f904507f-c542-443c-9be8-dae3ff9e6ed1" />

## Alarm creation to prevent the outage from high cpu and memory utilizaion issue

 Go to the monitoring section of the instance

click on the CPU utilization option, and then select Create an alarm on this query

<img width="1902" height="741" alt="image" src="https://github.com/user-attachments/assets/55af4d21-2564-44b0-924a-777d60014776" />

Fill in all the details and select the compartment where the instance is created

<img width="1903" height="796" alt="image" src="https://github.com/user-attachments/assets/53eed41d-d8fd-43ae-89d2-4ef13891fd70" />

<img width="1895" height="513" alt="image" src="https://github.com/user-attachments/assets/a657b2bd-c601-40e6-9ff1-ffb60b733869" />

In Define Alarm Comapartment Select Root compartment (because we have created Topic in root compartment)

<img width="1921" height="822" alt="image" src="https://github.com/user-attachments/assets/0b9cee00-c2e3-43a6-8134-052dd179837d" />

<img width="780" height="681" alt="image" src="https://github.com/user-attachments/assets/7212b130-4d68-4752-a82a-4c2e7a6df1e8" />

alarm created
<img width="1662" height="830" alt="image" src="https://github.com/user-attachments/assets/e81179ed-c10d-4ed0-a319-957591835bc6" />

to check the alarm use below navigation

<img width="1937" height="688" alt="image" src="https://github.com/user-attachments/assets/53cf9fca-75d7-448a-b661-b121a638ad0f" />

<img width="1862" height="707" alt="image" src="https://github.com/user-attachments/assets/7c11976b-1f42-47fd-919b-e84ed64fae61" />

<img width="1652" height="603" alt="image" src="https://github.com/user-attachments/assets/c9afdeb6-bd72-483d-bea3-669856f09e28" />

alert received via email

<img width="1642" height="803" alt="image" src="https://github.com/user-attachments/assets/483882bd-7596-4eb3-b971-2647b8747e56" />

