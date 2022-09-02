1) Заходим в общие настройки Agent DVR

![image_03](https://user-images.githubusercontent.com/64090632/188038779-18c742e4-f3b1-4e15-87ee-83690e21254d.png)

2) Выбираем интеллект

![image_04](https://user-images.githubusercontent.com/64090632/188038822-7dda7a28-648e-4f6a-a462-99211aada666.png)


3) Указываем IP и порт deepstack своего сервера и сохраняемся

![image_05](https://user-images.githubusercontent.com/64090632/188038839-16693fae-164d-4676-97e6-508027b785bd.png)


4) Заходим в настройки камеры

![image_06](https://user-images.githubusercontent.com/64090632/188038857-4aa2e8e1-5969-48b8-a6f4-1c342c3f5e04.png)


5) Нажимаем редактировать камеру

![image_07](https://user-images.githubusercontent.com/64090632/188038871-bb06e8e5-e97e-4baa-aa38-ed64f1663dba.png)


6) Выбираем действия

![image_08](https://user-images.githubusercontent.com/64090632/188038882-df4b4d5a-e0f6-49c9-9071-b27d01b5e556.png)


7) Добавляем нужные нам действия

![image_09](https://user-images.githubusercontent.com/64090632/188038895-d60c3e2e-2058-4634-8786-c98463839eac.png)


8) Создаем действие для распознавание лица. Передавать в ХА будем через MQTT. Топик можно создать любой. Важно при создании MQTT сенсора верно указать топики. 

![image_10](https://user-images.githubusercontent.com/64090632/188038907-128fd7b0-7ea5-44ba-99d5-d852dab0eff8.png)


9) Создаем действие для распознавания лица. При прекращении движения, статус будет выключен. Если этого не сделать, то имя опознанного лица останется. Можете не использовать это действие, если не хотите, чтобы имя исчезало при прекращении движения 
![image_11](https://user-images.githubusercontent.com/64090632/188038969-a1f32a48-2428-4ad9-aa21-562a93775233.png)


10) Создаем сенсор обнаружения движения. Это нам пригодится для того, чтобы запускать в ХА интеграцию Deepstack Face для распознавания лица

![image_12](https://user-images.githubusercontent.com/64090632/188038996-35d0be2d-33cd-44b1-8da6-f399e96027cc.png)


11) Создаем сенсор прекращения обнаружения движения.

![image_13](https://user-images.githubusercontent.com/64090632/188039006-282de601-ff48-4ef4-8dd9-433c11cd4b2d.png)


12) Открываем раздел "Распознавание лиц"

![image_14](https://user-images.githubusercontent.com/64090632/188039032-b6ac0207-e22b-4e22-b5e7-bff13de9710d.png)


13) В настройках распознавание лиц выбираем детектировать, указываем уверенность и включаем функцию распознавание лица

![image_15](https://user-images.githubusercontent.com/64090632/188039061-c8007d67-4c3d-4fa6-9b79-bcf539c45650.png)

14) Открываем раздел "Следящее устройство"

![image_16](https://user-images.githubusercontent.com/64090632/188039082-ef2b90e5-268d-465a-bbdf-8cbb8024940c.png)

15) Указываем фиксировать только объекты. Если укажем простой режим, то фиксировать будет все, даже включение и выключение света и животных. Объекты фиксируют только то, что мы указали в фильтры объекты, это может быть только люди или люди и собака или машина. Распознает только указанный объект из фильтра.

![image_17](https://user-images.githubusercontent.com/64090632/188039103-afb0d697-1903-42bb-b311-dae56062fdaf.png)

16) Открываем раздел "Объекты"

![image_18](https://user-images.githubusercontent.com/64090632/188039125-2003cf2d-5a91-4812-9daa-03edf769ca1b.png)


17) В этом разделе "Объекты" мы указываем на какие объекты камера должна реагировать.

![image_19](https://user-images.githubusercontent.com/64090632/188039153-89d21a86-cf2d-44c5-a628-2a5eb161a244.png)


18) Потом нам надо применить сохраненные параметры. Можно еще и перезапустить Agent DVR

![image_20](https://user-images.githubusercontent.com/64090632/188039168-5b0d9a1c-ffa8-4a85-bb99-3b567be395df.png)


19) Перезагружаем Agent DVR

![image_21](https://user-images.githubusercontent.com/64090632/188039183-8e4cfae6-fafd-4dc0-a236-fe2db69aadde.png)



Создаем сенсоры для Agent DVR и выводим их в Lovelace
```
# Сенсоры через MQTT
sensor:
  - platform: mqtt
    name: "agentdvr eufy camera hall motion"
    state_topic: "Agent/cameras/eufy camera hall/motion"
    icon: mdi:webcam

  - platform: mqtt
    name: "agentdvr eufy camera hall face detected"
    state_topic: "Agent/cameras/eufy camera hall/face"
    icon: mdi:webcam

  - platform: mqtt
    name: "agentdvr eufy camera hall motion detected"
    state_topic: "Agent/cameras/eufy camera hall/motion detected"
    icon: mdi:webcam

  - platform: mqtt
    name: "agentdvr eufy camera hall object detected"
    state_topic: "Agent/cameras/eufy camera hall/object detected"
    icon: mdi:webcam
```

Вот так выглядит панель и сам сенсор в панели разработчика

![image_22](https://user-images.githubusercontent.com/64090632/188039399-9f4a140d-51bf-42ff-a05e-c529774d1090.png)
![image_23](https://user-images.githubusercontent.com/64090632/188039403-e9aaf75a-3c29-4cc7-a382-c151b46e2c26.png)

