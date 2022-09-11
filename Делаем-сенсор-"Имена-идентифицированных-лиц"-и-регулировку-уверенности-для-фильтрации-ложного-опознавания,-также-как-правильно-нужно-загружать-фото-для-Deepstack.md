Я использую [packages](https://www.home-assistant.io/docs/configuration/packages/). 
Читаем статью [ Удобная настройка (конфигурация) Home Assistant](https://sprut.ai/client/blog/3180). 
Прописывается это в configuration.yaml следующим образом

```
homeassistant:
  packages: !include_dir_named includes/packages # Размещаем любые конфигурации в папке packages
```
**Как сделать сенсор c атрибутами?**

Про создание сенсора с атрибутами читаем блог [Ивана Бессарабова](https://ivan.bessarabov.ru/wiki/home-assistant/template-sensor)

**Создание template сенсора с атрибутами**

Можно создать сенсор и управлять не только содержимым стейта, но и тем что содержится в атрибутах. Вот пример:

```
input_text:
  t_state:
  t_attribute:

sensor:
  - platform: template
    sensors:
      my:
        value_template: "{{ states('input_text.t_state') }}"
        attribute_templates:
          a: "{{ states('input_text.t_attribute') }}"
```
 
В папке packages создаем файлик с любым именем, я назвал `face_identify_deepstack_sensor.yaml`

В файлик `face_identify_deepstack_sensor.yaml` вставляем код, где `image_processing.detect_face_eufy_camera` это имя моей камеры (конфиг deepstack ниже) и еще я использую вспомогательный элемент число `input_number.deepstack_confidence_face`. Оно позволяет регулировать уверенность распознавания лица через lovelace. Вам вместо `image_processing.detect_face_eufy_camera` нужно указывать имя своей камеры

```
sensor:
  - platform: template
    sensors:
      persons_names:
        friendly_name: 'Имена идентифицированных лиц'
        icon_template: mdi:face-recognition
        value_template: >
          {% set detect_face = state_attr('image_processing.detect_face_eufy_camera','faces') | selectattr('faces','!=','name')| map(attribute='name') | join(', ') %}
          {% set confidence_face = state_attr('image_processing.detect_face_eufy_camera','faces') | selectattr('faces','!=','confidence')| map(attribute='confidence') | join(', ') %}
          {% set set_confidence = states('input_number.deepstack_confidence_face')%}
          {% if detect_face and confidence_face >= set_confidence %}
          {{ state_attr('image_processing.detect_face_eufy_camera','faces') | selectattr('faces','!=','name')| map(attribute='name') | join(', ') }}
          {% else %}
          unknown
          {% endif %}
        attribute_templates:
          faces: "{{ state_attr('image_processing.detect_face_eufy_camera','faces') }}"
          total_faces: "{{ state_attr('image_processing.detect_face_eufy_camera','total_faces') }}"
          total_matched_faces: "{{ state_attr('image_processing.detect_face_eufy_camera','total_matched_faces') }}"
          matched_faces: "{{ state_attr('image_processing.detect_face_eufy_camera','matched_faces') }}"
          last_detection: "{{ state_attr('image_processing.detect_face_eufy_camera','last_detection') }}"
          friendly_name: "{{ state_attr('image_processing.detect_face_eufy_camera','friendly_name') }}"
          device_class: "{{ state_attr('image_processing.detect_face_eufy_camera','device_class') }}"
```
Создаем в Home Assistant вспомогательный элемент число `input_number.deepstack_confidence_face`. 

1) Если делать через GUI

![image_01](https://user-images.githubusercontent.com/64090632/188037494-9591d3ab-dba9-442f-88f2-03822803722d.png)


2) Если делать через через yaml. В файлик `input_number.yaml`

```
deepstack_confidence_face:
  name: "Deepstack: Уверенность распознавания лица"
  min: 40
  max: 100
  step: 1
  mode: slider
  icon: mdi:face-recognition
```



Вот эти настройки мы используем для работы deepstack
```
image_processing:
  - platform: deepstack_face
    ip_address: 192.168.1.47
    port: 5100
    timeout: 10000
    detect_only: False 
    save_file_folder: /config/www/deepstack/snapshots/
    save_timestamped_file: False
    save_faces: False
    save_faces_folder: /config/www/deepstack/faces/
    show_boxes: False
    source:
# Подключаем камеру Eufy Indoor Cam 2K Pan & Tilt
      - entity_id: camera.eufy_camera_hall
        name: detect_face_eufy_camera  #( это имя нашей камеры, как мы тут именуем, так и будет называться, поэтому у меня оно именуется image_processing.detect_face_eufy_camera)
```
**Пояснение по опциям**
**detect_only:** Настройка detect_only = True приводит к более быстрой обработке, чем режим распознавания, но любые обученные лица не будут перечислены в атрибуте matched_faces
**save_timestamped_file:**  Сохранять ли в папку фото с последней датой снимка - да\нет
**save_faces:** Сохранять ли лица в папку - да\нет
**show_boxes:** Включить\выключить выделение лица красной рамочкой - да\нет

**Рекомендация по обучению deepstack**
Для правильной работы распознавания лиц deepstack я использую фото с разными углами, это позволит более правильно распознавать лица человека. Если загружать фото которые смотрят прямо, то при угловом обзоре часто будет ошибочное распознавание. Также обязательно нужно использовать уверенность, чем выше уверенность, тем правильнее будет опознавать лицо. Самый оптимальный вариант для распознавания лица, это уверенность не ниже 70. Поэтому я создал 
 
![persons faces](https://user-images.githubusercontent.com/64090632/188037405-03f95dce-d0de-4632-920f-8196f864aad3.jpeg)



