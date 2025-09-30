## Libraries used (so far)
```
#include <WiFi.h>
#include <PubSubClient.h>
#include <HTTPClient.h>
#include <Adafruit_NeoPixel.h>
#include <Preferences.h>
#include <Update.h>
#include <string.h>
#include <time.h>

#include <BLEDevice.h>
#include <BLEUtils.h>
#include <BLEServer.h>
```

This project aims to create a wireless RGB lighting system where you can set patterns, duration and schedules for different lighting effects through MQTT.

## BLE
Upon startup, the ESP32 initializes a BLE protocol. Using a custom callback class 'MyBLECallbacks', the device waits to receive the SSID and password for Wi-Fi connection from the user's phone.

<img width="696" height="438" alt="354148606-9c99d517-3888-4178-b44d-b99c031fd93d" src="https://github.com/user-attachments/assets/33fef53f-2d77-4e24-b071-8bc72f5dd533" />



## MQTT
When we receive a topic of interest in the 'callback' function we separate the ID and proceede based on the topic.

After we connected to Wifi and MQTT, we find the 'Station MAC' adress in order to create our subscribed and publish topics:

#### Subscribed
* 'Station MAC'/Event/Add - to setup an event
* 'Station MAC'/Scene/Add - for providing the scene and ID
* 'Station MAC'/Scene/Delete- for deleting a scene
* 'Station MAC'/Trigger/Scene - to activate a scene right now
* 'Station MAC'/Trigger/Color - to set the LED to a specific color
* 'Station MAC'/Update - for OTA

#### Publish
* 'Station MAC'/Scene/List - Lists the number of scenes and their IDs present on the board
* 'Station MAC'/Scene/Show - Shows a scene and it's ID

### Event/Add
Topic format: `ID;type;hour:minute` or `ID;type;hour/minute`
#### Event
```
typedef struct schedule
{
    uint8_t id;
    char type;
    uint8_t hour;
    uint8_t minute;
    time_t lastOccurence; // only used for 'r' events
} Event;
```

An Event is of 2 types:
1. regular ('r') - triggers a scene every x time
2. date  ('d') - triggers a scene at a specific time of day

Example: _**4;d;08:10**_ or _**4;r;00/05**_

The event is then stored in a global array using the 'addEvent' function.

### Scene/Add
Topic format: `ID;R,G,B,mode,duration;R,G,B,mode,duration; ... ;R,G,B,mode,duration;` (up to 16 Actions)
#### Action
```
typedef struct action
{
    uint8_t R;
    uint8_t G;
    uint8_t B;
    bool mode;
    uint16_t duration; //ms
} Action;
```

An Action has 2 mode:
1. instant (0) - after the given duration, the LEDs switch to the RGB value in the Action struct
2. fade  (1) - the LEDs slowly change color to the RGB value in the Action struct over the given duration

Example: _**4;255,0,0,1,500;0,255,0,1,500;0,0,255,1,500;255,255,255,1,500;255,255,255,1,500;255,255,0,1,500;255,0,0,1,500;0,0,0,1,500;**_

Later on, the scene and it's ID are written to flash and brought back when they need to be triggered;

### Scene/Delete
Topic format: `ID`

Deletes a scene from flash.

### Trigger/Color
Topic format: `R;G;B;`

Stops all the current active Action Tasks and sets the color of the LED to the given values.

### Trigger/Scene
Topic format: `ID`

Instantly pulls the given scene from flash and activates it.

### Update
Topic format: `'(URL)'/firmware.bin`

Through a node.js server, we upload/fetch a binary while so that we can implement OTA.

## Flash memory
Using the Preferences.h library in setup:

<img width="442" height="39" alt="346116807-15944657-6e9c-49e9-9be5-c92df77b660a" src="https://github.com/user-attachments/assets/3ce4ae6c-5007-43e9-a82a-626c814b12e2" />

Before we can read/write we need to generate the key based on the given ID

```
char key[20];
char b_id[10];
sprintf(b_id, "%d", id);
strcpy(key, b_id);
strcat(key, "_scene_");
```
Example key: **4_scene_**

We also have a key for storing the number of IDs ("nrIDs") and for the list of IDs ("IDs"). 

### Write
The function 'writeActionsToFlash' is used to separate the individual Actions from a scene and write them to flash using our key.

```
    Action Aactions[16];

    uint8_t numActions = 0;
    unsigned int i = 0;

    while (i < length)
    {
        uint8_t *ptr = (uint8_t *)&Aactions[numActions];
        for (uint8_t j = 0; j < 4; j++)
        {
            uint8_t result = 0;

            while (pay[i] != ',')
            {
                result = result * 10 + (pay[i] - '0');
                i++;
            }

            *(ptr + j) = result;
            i++;
        }
        Aactions[numActions].duration = 0;
        while (pay[i] != ';')
        {
            Aactions[numActions].duration = Aactions[numActions].duration * 10 + (pay[i] - '0');
            i++;
        }
        numActions++;
        i++;
    }
```

After we separated the Actions and stored them in a local Action array, we write them to flash:

<img width="667" height="53" alt="346476840-87705062-85d5-4e0d-96dc-86ed5636e29d" src="https://github.com/user-attachments/assets/78f6289c-be6d-4251-b57e-f1c47ee42560" />

We then check if the ID is already present or not, and, if it is new, we update "nrIDs" and "IDs"

<img width="687" height="51" alt="355029133-e898e20a-fc0b-42e0-a52b-7a89726008b4" src="https://github.com/user-attachments/assets/87bf8f62-4be1-488b-af08-54367df3426e" />

### Read
The function 'readActionsFromFlash' clears the global Action array with memset then stores the scene corresponding to the given ID and store the number of Actions in said scene in 'com_size'.

<img width="475" height="101" alt="346509414-e5267566-7c18-4ab2-a5fd-42e818ee5f83" src="https://github.com/user-attachments/assets/254f3ae8-a18e-4a00-95af-8470326e13ca" />

## Tasks

For running events in parallel to the 'loop' function we use the following tasks:

* Action Mode
  1. instant (0) - vTaskDelay(duration) then we change the RGB values the ones of our Action
  2. fade  (1) - calculate the step for each color variable based on the initial and desired color and based on duration then we add the steps to our RGB variables every 1 ms for the duration
* Check Time - every 1 min it checks whether a schedule requirements are met to trigger a scene

### Action Mode Task

The 'vActionMode' task is created in setup and immediately suspended. After a scene has been pulled from flash, we set 'current_com' to 0 and resume the task. Once we iterate through all the Actions, we suspend the task until it is needed again. 

<img width="974" height="131" alt="357358410-0f698665-063e-4244-b6b6-b4af0735f313" src="https://github.com/user-attachments/assets/332087a2-049b-4eb4-a8f7-976abe2b6d5c" />

### Check Time Task

Firstly, we configure the boards internal time to Romania time using NTP:

<img width="405" height="104" alt="346537831-1413485c-616d-493c-a3ee-acff8ebba0c5" src="https://github.com/user-attachments/assets/0b518b57-7726-4ec9-9a70-58b6c9f72e7c" />

<img width="624" height="36" alt="346531326-99a1be52-288a-45d8-a1a4-2bedc80dacd6" src="https://github.com/user-attachments/assets/09b5ed83-6e84-41a8-81a4-a3067f9d3d43" />

We then call the 'startTimeTask' to begin our schedules for 'r' (regular) and 'd' (date) Events:
```
for (i = 0; i < nr_events; i++)
    {
        if (events[i].type == 'd')
        {
            if (currentTime.tm_hour == events[i].hour && currentTime.tm_min == events[i].minute)
            {
                ev = true;
                break;
            }
        }
        else if (events[i].type == 'r')
        {
            time_t now = mktime(&currentTime);
            if (difftime(now, events[i].lastOccurence) >= getSeconds(events[i]))
            {
                ev = true;
                events[i].lastOccurence = now;
                break;
            }
        }
    }
```
```
if (ev)
    {
        printLocalTime(currentTime);
        Serial.print("ID:");
        Serial.println(events[i].id);
        readActionsFromFlash(events[i].id);
        startTasks();
    }
```
