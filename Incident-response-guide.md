# Incident response

With S1EM, you have tools like TheHive and Cortex for the incident response.

When your alert arrives in TheHive:

![Alert_send_to_thehive](https://user-images.githubusercontent.com/18678787/119391415-9be9ae80-bcce-11eb-9332-e723f8f64613.PNG)

You can click on **Preview import** for see the alert:

![Alert_thehive](https://user-images.githubusercontent.com/18678787/119391513-b459c900-bcce-11eb-89df-c3bba86a4930.PNG)

Click on **Import**

![TheHive](https://user-images.githubusercontent.com/18678787/120111833-b8289800-c173-11eb-94ae-feac7f2aed18.PNG)

Your case is create and click on **Observables**:

![TheHive2](https://user-images.githubusercontent.com/18678787/120112005-5caada00-c174-11eb-875f-12d9442e6081.PNG)

Select all observables ( **1** ), click on **Selected observables** ( **2** ), click on **Run analyzers** ( **3** ):

![TheHive3](https://user-images.githubusercontent.com/18678787/120112172-07bb9380-c175-11eb-8b00-c34b006c4578.PNG)

Select the analyzers that you want and click on **Run selected analyzers**:

![TheHive4](https://user-images.githubusercontent.com/18678787/120112362-c7a8e080-c175-11eb-9794-955dff509c77.PNG)

TheHive send to cortex the observables for analyse:

![TheHive5](https://user-images.githubusercontent.com/18678787/120112715-3b97b880-c177-11eb-9317-f6cb051b6147.PNG)

If you want do an analyze with **Yara** , click on **New analysis** and select **Data type** on **File**:

![Cortex](https://user-images.githubusercontent.com/18678787/120112786-a34e0380-c177-11eb-95c1-9a42e4c3fefd.PNG)

Drag and drop the file, select **Yara_2_0** and click on **Start**