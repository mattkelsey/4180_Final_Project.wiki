# Skittle Sorter
**Team Members: Kia Mauricio and Matthew Kelsey**
**Georgia Institute of Technology**

Demo: https://www.youtube.com/watch?v=0TPc_Z-rKR8

## Table of Contents

Project Idea

Parts List

Schematic and Assembly

Source Code

Going forward

## Project Idea
Apartment 1607 has 5 roommates, each of the 5 like a different flavor of skittles. Unfortunately, they do not have time to sort the skittles every time they open a new bag. We will create a machine to sort the skittles based on their color.

A user interface will be provided. As the skittles are being the count of each color will be sent to a hosted web-page using the Huzzah. This way, the roommates can check how many of each color has been sorted at any time. The user will also be able to start and stop the machine’s sorting via the web-page.

This interface offers the ability to check the count of the sorted skittles which sets our project apart from similar projects. Additionally, we will add an LCD screen that updates with the current status of the sorting (which skittle color is detected and whether there are any errors).

### Some similar projects
***M&Ms and Skittles sorting machine by Willem Pennings***

Link to video: https://www.youtube.com/watch?v=ceGlMV4sHnk

This project inspired our the design of our indexer, the part that takes in skittles and ensures that only a single skittle is color detected and dropped into the sorting chute (as described later).

***skittleSorter by raj1995***

Link to webpage: https://os.mbed.com/users/raj1995/code/skittleSorter/docs/tip/main_8cpp_source.html

Although we couldn't find any videos of this project, this code seems to be part of a project with a similar idea.

## Parts List
* 1x [Mbed LPC1768](https://www.sparkfun.com/products/9564)
* 2x Futaba Sp-128 Servo (no longer sold, but any equivalent sized servo will work)
* 1x [Adafruit Huzzah ESP8266](https://www.adafruit.com/product/2471)
* 1x [HiLetgo TCS-34725 Color Sensor](https://www.amazon.com/HiLetgo-TCS-34725-TCS34725-Recognition-Arduino/dp/B0749GNL56/)
* 1x [TB6612FNG Dual 1A Motor Driver](https://www.sparkfun.com/products/14451)
* 1x [5v power supply](https://www.getfpv.com/happymodel-6-in-1-1s-lipo-lihv-battery-charger.html) (We used a 1 cell battery charger for RC models with a 3 cell battery input because we already had it. Any power 5v power supply that can supply 1.5Amps will work)
* 1x [uLCD-144G2](https://www.sparkfun.com/products/11377)
* 1x [Dagu HiTech DG01D motor](https://www.amazon.com/Dagu-HiTech-Ele-DG01D-W-Breadboard/dp/B01KHWFD16)
* Jumper wires ([here](https://www.sparkfun.com/products/12794) and [here](https://www.sparkfun.com/products/11026))

**3D Printed Parts**

All 3D printed parts can be found in [this OnShape assembly](https://cad.onshape.com/documents/e7d661d5503e74dac6d1cfb7/w/f20df413c35298dc1d8a9bca/e/c29bc729c32d70cbd9a0d21a?renderMode=0&uiState=61b81db2d14817245934c3df). They can be directly exported to a slicer for printing!

## Schematic and Assembly

Schematic:
![schematic](https://scontent-iad3-1.xx.fbcdn.net/v/t1.15752-9/260765594_1066610977430118_4681348832438312455_n.png?_nc_cat=103&ccb=1-5&_nc_sid=ae9488&_nc_ohc=W-68NmsBJzgAX-Y1XBE&_nc_ht=scontent-iad3-1.xx&oh=03_AVLE0MqCqH9uhDrSiqTGCvQznZqmTlGxKPMehvCtR7v6mw&oe=61DE8D4E)


Below you can see the assembly for the inside of the skittle sorter. Once all the pieces are in place, the box it is assembled inside can be folded into a cube. This makes maintenance easy because instead of digging inside the cube, you can simply unfold the device to access the components.

![layed out](https://lh3.googleusercontent.com/B-yyio_qIG667n69EOjknoCv64arGyMy1z-bO-Isgi9NMupt0Z6TLrcSex_s7M3DZrnRfk_4IK6C-ttXdF_xEZBEnnyFYIEhZc9R_d2fLKEM2s1HxZCRjjL3D-UtJ6dlAyh0-MECBXvgEXAiUmECFtIRzbrVT9u9Ozpb2r5_fer5ZmLcb1loP7nbVc35ad6x9mHGbxo-wY59Wen80nHZZT1iKo0il1sLVMthjQnc4oVKWyVM3WJ_9_b1vqvmwAgwCnq0ovqEd5ZkBg2yOuCEx_QgnM8XzDvFRhkwlF1gLXvJYJS1IC08nadP_ibhl01YV8i917zsqZavvIQ0d0U6SSG1BPZNL1U1PJDV9bTjKf5RatoqunYiDn45AoOwRB3tIX5SebMHV6-9xX8BcxurFORrpDqi8UzI9-G4g5F3bxPnxEFLu_TBWgeLPaYN2V00eanJipJTQXfBksqVBrCAxAjeNAHlvaX5UTvmYFL0HBzFxs7jiVvjDzUdinOW3UCwpcHvxVQwMWdhJ_pmRnB_y0YSMlN_NVpX3Ua7fyRP5ctouSLYw__Ku8JK1Zed12iIvwsqXYBZNwOivdjOLWOq4tUMMI9G1_3o5m8kP7pAruz5JIhI7mUyi6MTSogX_8iKXZlJ2m8W2yrtRoTDoUuZtBfcIosZpzU1hATU3mg1WdteKqFkCbjJjt2yYGupqYROL2FKRJmtMStT0amXB0PATn7I=w770-h1026-no?authuser=0)

Once the box is folded, the sorting mechanism and chute servo can be mounted as seen here:
![assembled](https://lh3.googleusercontent.com/I-uLngkXrbj8bUwMxjZMmtZcb3-1Nw0MqKDSv8_kEeuXt0_uJYjyX7qd2cO4ig53HRrz_M5RVogErM-5JJko0QXx_uAYcjcT9phhUB9Rz9c_xsYqT_M4abcK4wBORjxEZBr2_sK2qu-G8_e5RoGRMy95vOG-p8gF7uGE4omQRzpAeC-9yPc8j5W-u2qarBiHnBgwlO6ll2XsiPqTZOaHIOgM_auvid0iWd3MMNX7sjfvE2UGJyVry01aTjODfNjbH0nQ1H-9DJ0kn0_mdGwVcAfFg1HO8oXAv2tIUIydQDlk1x2NQwYAK6LPkf5IErWNInDbNt4awO3faQGjdkqftPW9EjTs2lwhdBOdxtZDoQYgWGOhIUXqDgof8r0fyhGR1bjQULHamW6XuY7gXfjyOZZM2DedtyxbL_goj9ZAPySaxqshIqfn_Hx52NHnbNJbYDFVnnIiROZHMhWC7F4Qclm1O8f5zGQAtV0Rfa9ZRtR8xuEL4-Gc2B6yAaCeDzjnNvK9Vh7B-m7SwCFxBLFt3LkOLvKv6D1Bq6_Si9dprNPHtwLsmAZ9h-LT8-Gb1_zsAM9DhnDLP_3Uw8L94krXIYWXrZ-o-DOchQ2jc2umpf4n6Lz_EOHaqENaAVRv7UfG0eDhJRLrAt4xe7A6lcsnwM6Dbdt4RQ6b_Z8kFMghBsI6TL-Qke5WQvMdjHPH0C8iTVyOtS84v_jzhFtmH0hup1Fu=w722-h962-no?authuser=0)

![complete](https://lh3.googleusercontent.com/_qVZIuxOuzMrhxka_WknLIannqonpWhxGdv5vVZleafwxQ_kX3k-AdbSwPQCYmnMIg-6l0M88jVDgT5wyUhuz3YF4--SLgL87IyihERDfP3kQo7N9itg43nv7Pxb0WdpIJ1FcuXty9MitEt3hgN6J_o5DTZjb_QGHcbEthpXhLQmUPVVMGhHQATDcN946fruFWnbxVn0NZA9vh8qUirJLu3ZwS9NPAIF5ErTYAcPOdgxAl9gQ0QGFJfiQxg9adMCwUQKkAn1akhBfVB3BPTRioQPyoi1GnMEa_tqsygWoVG5tGdwSbrEAY403KxNI08PdjUztbiKsdvuwCrsNqjZ-HZl0h10Mqu9fnKVOKOxg9EGAwIx8Iqud8u7y8z9YnNNSCYHENrkK62IG6GCnxPMSiUE9ro2Og2SXAvK2q-s2fiNGtkKuDOpzg3wZxuRkN4mdNFnhkNL3V_a31tUOPMDvDX-1wWixqrDBXOXAeVjO22Tw3zsapJAD3sYiSFstabp2M_pOj3JBruRLiuuh3qxwyuTQBu7QeOg3_OqhD9I8uMwt9a4U14tJUI3nYtNOp9v4IFSyl7Y0SZfClwZZCEFNJ3aQUfv6i5t_2VnOIqHEx_3AoaNhS49n__oxFtRTORMKTPVGS0RuP6HQgyQh9KfbLUSv7L5rU7FHclHIjagObxdguPmxTx0cZqvM0r6JwMhGjIUe9ULPtscgkH9SdeHgfc6=w996-h747-no?authuser=0)

## Source Code
Before running the main loop, the Huzzah needs to be setup using the [Huzzah_helloworld](https://os.mbed.com/teams/Ece-4180-team-who/code/huzzah_helloWorld/). Once it has been setup once, it will remember the SSID and password, so it does not need to be included in the main source code.


```c++
#include "mbed.h"

#include "Servo.h"
#include "math.h"
#include "Motor.h"
#include "uLCD_4DGL.h"

 
Serial pc(USBTX, USBRX);
Serial esp(p28, p27); // tx, rx
DigitalOut reset(p26);
DigitalOut led1(LED1);
DigitalOut led4(LED4);
DigitalOut led2(LED2); //LED2 will turn on when sending a color update


// HARDWARE

// Agitator Motor
Motor agitator(p23, p6, p5); // pwm, fwd, rev

// Servo
Servo index_servo(p21);
Servo slide_servo(p22);

//uLCD
uLCD_4DGL uLCD(p13,p14,p12); // serial tx, serial rx, reset pin;

// Color Sensor
I2C i2c(p9, p10); //pins for I2C communication (SDA, SCL)
int sensor_addr = 41 << 1;

// Converstion for RGB to HSV - helper functions
float max(float a, float b, float c) {
   return ((a > b)? (a > c ? a : c) : (b > c ? b : c));
}

float min(float a, float b, float c) {
   return ((a < b)? (a < c ? a : c) : (b < c ? b : c));
}




Timer t;
 
int  count,ended,timeout;
char buf[2024];
char snd[1024];
 
char ssid[32] = "Theory West - Resident";     // enter WiFi router ssid inside the quotes
char pwd [32] = ""; // enter WiFi router password inside the quotes
 
int should_stop = 1;

int skittle_count = 0;
int red_count = 0;
int yellow_count = 0;
int green_count = 0;
int purple_count = 0;
int orange_count = 0;

void SendCMD(),getreply(),ESPconfig(),ESPsetbaudrate();
 void dev_recv()
{
    led1 = !led1;
    while(esp.readable()) {
        char tmp = esp.getc();
        if (tmp == '~') {
            should_stop = 1;
        }
        if (tmp == '^') {
            should_stop = 0;
        }
        pc.putc(tmp);
    }
}
 
void pc_recv()
{
    led4 = !led4;
    while(pc.readable()) {
        esp.putc(pc.getc());
    }
}
 
 
int main()
{
    
    
    // ESP SETUP
    reset=0; //hardware reset for 8266
    pc.baud(9600);  // set what you want here depending on your terminal program speed
    pc.printf("\f\n\r-------------ESP8266 Hardware Reset-------------\n\r");
    wait(0.5);
    reset=1;
    timeout=2;
    getreply();
 
    esp.baud(9600);   // change this to the new ESP8266 baudrate if it is changed at any time.
 
    //ESPsetbaudrate();   //******************  include this routine to set a different ESP8266 baudrate  ******************
 
    ESPconfig();        //******************  include Config to set the ESP8266 configuration  ***********************
    pc.attach(&pc_recv, Serial::RxIrq);
    esp.attach(&dev_recv, Serial::RxIrq);
    
    
    // SKITTLE SORTER SETUP
    
    pc.printf("\r\n");
    pc.printf("--------------------------------------------\r\n");
    pc.printf("---------- Skittle Sorter! Start! ----------\r\n");
    pc.printf("--------------------------------------------\r\n");
    pc.printf("\r\n");
    uLCD.background_color(BLACK);
    uLCD.cls();
    uLCD.text_bold(ON);
    uLCD.text_height(1);
    uLCD.text_width(1);
    uLCD.text_string("Skittle Sorter", 0, 0, FONT_7X8, WHITE);
    uLCD.text_height(3);
    uLCD.text_width(3);
    uLCD.text_string("(T_T)7", 0, 1, FONT_7X8, WHITE);
    wait(3);
    
    pc.baud(9600);
    index_servo.calibrate(0.00085,90.0);
    slide_servo.calibrate(0.00085,90.0);
    
    // Connect to the Color sensor and verify whether we connected to the correct sensor. 
    pc.printf("---------- Connecting to Color Sensor ----------\r\n");
    i2c.frequency(200000);
    
    // Initialize color sensor
    pc.printf("---------- Initializing Color Sensor ----------\r\n");
    
    char timing_register[2] = {129,0};
    i2c.write(sensor_addr,timing_register,2,false);
    
    char control_register[2] = {143,0};
    i2c.write(sensor_addr,control_register,2,false);
    
    char enable_register[2] = {128,3};
    i2c.write(sensor_addr,enable_register,2,false);

    // continuosly get AP list and IP
    while(1) {
        if (should_stop == 1) {
            wait(.5);
            continue;
        }
        pc.printf("---------- Turning Servo to Start Position ----------\r\n");
        // Turn indexer to initial state
        index_servo = 1.0;
        wait(0.5);
        agitator.speed(0.6);
        wait(1.5);
        agitator.speed(0.0);
        wait(0.5);
        pc.printf("---------- Moving Skittle to Color Sensor Position ----------\r\n");
        // Turn skittle to color sensor
        index_servo = 0.5;
        wait(2);
        
        pc.printf("---------- Reading Color Sensor ----------\r\n");
        // Detect color
        char red_reg[1] = {150};
        char red_data[2] = {0,0};
        i2c.write(sensor_addr,red_reg,1, true);
        i2c.read(sensor_addr,red_data,2, false);
        
        int red_value = ((int)red_data[1] << 8) | red_data[0];
        
        char green_reg[1] = {152};
        char green_data[2] = {0,0};
        i2c.write(sensor_addr,green_reg,1, true);
        i2c.read(sensor_addr,green_data,2, false);
        
        int green_value = ((int)green_data[1] << 8) | green_data[0];
        
        char blue_reg[1] = {154};
        char blue_data[2] = {0,0};
        i2c.write(sensor_addr,blue_reg,1, true);
        i2c.read(sensor_addr,blue_data,2, false);
                
        int blue_value = ((int)blue_data[1] << 8) | blue_data[0];
        
        // print sensor readings
        pc.printf("Red (%d), Green (%d), Blue (%d)\n", red_value, green_value, blue_value);
        
        // convert rgb to hsv
        float h;
        float s;
        float v;
   
        float r = (float)red_value;
        float g = (float)green_value;
        float b = (float)blue_value;
        r /= 255.0;
        g /= 255.0;
        b /= 255.0;
        float cmax = max(r, g, b); // maximum of r, g, b
        float cmin = min(r, g, b); // minimum of r, g, b
        float diff = cmax-cmin; // diff of cmax and cmin.
        if (cmax == cmin)
            h = 0.0;
        else if (cmax == r)
            h = fmod((60.0 * ((g - b) / diff) + 360.0), 360.0);
        else if (cmax == g)
            h = fmod((60.0 * ((b - r) / diff) + 120.0), 360.0);
        else if (cmax == b)
            h = fmod((60.0 * ((r - g) / diff) + 240.0), 360.0);
            
        if (cmax == 0.0) {
            s = 0.0;
        } else {
            s = (diff / cmax) * 100.0;
        }
           
        v = (cmax * 100.0);
        pc.printf("Hue (%f), Saturation (%f), Value(%f) \n", h,s,v);
        
        // correspond hue to color
        pc.printf("---------- Detecting Color ----------\r\n");
        // if saturation is less than 30, purple, else check the hue
        uLCD.cls();
        uLCD.text_bold(ON);
        uLCD.text_height(6);
        uLCD.text_width(6);
        uLCD.text_mode(TRANSPARENT);
        if (s <= 30.0) {
            pc.printf("Skittle is: Purple\n");
            uLCD.filled_circle(63, 65, 40, 0x5C00BF);
            uLCD.text_char('P', 1, 1, WHITE);
            slide_servo = 0.1;
            skittle_count++;
            purple_count++;
        } else if (h <= 13.0) {
            pc.printf("Skittle is: Red\n");
            uLCD.filled_circle(63, 65, 40, 0xFF1500);
            uLCD.text_char('R', 1, 1, WHITE);
            slide_servo = 0.3;
            skittle_count++;
            red_count++;
        } else if (h <= 25.0 && h > 13.0) {
            pc.printf("Skittle is: Orange\n");
            uLCD.filled_circle(63, 65, 40, 0xFF9900);
            uLCD.text_char('O', 1, 1, WHITE);
            slide_servo = 0.5;
            skittle_count++;
            orange_count++;
        } else if (h <= 75.0 && h >= 50.0) {
            pc.printf("Skittle is: Yellow\n");
            uLCD.filled_circle(63, 65, 40, 0xFFF700);
            uLCD.text_char('Y', 1, 1, WHITE);
            slide_servo = 0.7;
            skittle_count++;
            yellow_count++;
        } else if (h <= 125.0 && h >= 105.0) {
            pc.printf("Skittle is: Green\n");
            uLCD.filled_circle(63, 65, 40, 0x00ED20);
            uLCD.text_char('G', 1, 1, WHITE);
            slide_servo = 0.9;
            skittle_count++;
            green_count++;
        } else {
            pc.printf("Error Reading Skittle Color\n");
            //uLCD.filled_circle(63, 65, 40, 0xFF1500);
            uLCD.text_char('?', 1, 1, WHITE);
        }
        
      //  //Send the count # to the webpage
        sprintf(snd, "tot,r,y,g,o,p=%d,%d,%d,%d,%d,%d\r\n", skittle_count, red_count, yellow_count, green_count, orange_count, purple_count);
        SendCMD();
        getreply();
        wait(0.5);
        
        // Move shoot to correct bin
        pc.printf("---------- Moving Skittle to Drop Position ----------\r\n");
        // Drop Skittle
        index_servo = 0.0;
        wait(0.5);
        pc.printf("---------- Skittle Sorted ----------\r\n");
        pc.printf("\r\n");
    }
}
 
// Sets new ESP8266 baurate, change the esp.baud(xxxxx) to match your new setting once this has been executed
void ESPsetbaudrate()
{
    strcpy(snd, "AT+CIOBAUD=74880\r\n");   // change the numeric value to the required baudrate
    SendCMD();
}
 
//  +++++++++++++++++++++++++++++++++ This is for ESP8266 config only, run this once to set up the ESP8266 +++++++++++++++
void ESPconfig()
{

        wait(5);
        pc.printf("\f---------- Starting ESP Config ----------\r\n\n");
        strcpy(snd,".\r\n.\r\n");
        SendCMD();
        wait(1);
        pc.printf("---------- Reset & get Firmware ----------\r\n");
        strcpy(snd,"node.restart()\r\n");
        SendCMD();
        timeout=5;
        getreply();
        pc.printf(buf);

    pc.printf("\n\n\n  If you get a valid (non zero) IP, ESP8266 has been set up.\r\n");
    pc.printf("  Run this if you want to reconfig the ESP8266 at any time.\r\n");
    pc.printf("  It saves the SSID and password settings internally\r\n");
    wait(10);
    
    //Send the initial count # to the webpage
    strcpy(snd, "tot,r,y,g,o,p=0,0,0,0,0,0\r\n");
    SendCMD();
    getreply();
    wait(0.5);
        
    pc.printf("\n---------- Setting up http server 1 ----------\r\n");
                  
    strcpy(snd, "srv=net.createServer(net.TCP)\r\n");
    SendCMD();
    wait(.4);
    strcpy(snd, "srv:listen(80,function(conn)\r\n");
    SendCMD();
    wait(.4);
    strcpy(snd, "conn:on(\"receive\",function(conn,payload)\r\n");
    SendCMD();
    wait(.4);
    
    // tilda character used to stop program
    strcpy(snd, "if string.find(payload, \"GET /stop\") then print (\"~\"); conn:send(\"OK\")  elseif string.find(payload, \"GET /start\") then print(\"^\"); conn:send(\"OK\") else ");
    SendCMD();
    wait(.4);
    strcpy(snd, "conn:send('total-'..tot..' r-'..r..' g-'..g..' y-'..y..' o-'..o..' p-'..p..'') end\r\n");
    SendCMD();
    wait(.4);

    strcpy(snd, "end)\r\n");
    SendCMD();
    wait(.4);
        
    strcpy(snd, "conn:on(\"sent\",function(conn) conn:close() end)\r\n");
    SendCMD();
    wait(.4);
    strcpy(snd, "end)\r\n");
    SendCMD();
    
    wait(0.3);
    timeout=0;
    getreply();
    pc.printf(buf);
    pc.printf("\n---------- DONE ----------\r\n");
}
 
void SendCMD()
{
    esp.printf("%s", snd);
}
 
void getreply()
{
    memset(buf, '\0', sizeof(buf));
    t.start();
    ended=0;
    count=0;
    while(!ended) {
        if(esp.readable()) {
            buf[count] = esp.getc();
            count++;
        }
        if(t.read() > timeout) {
            ended = 1;
            t.stop();
            t.reset();
        }
    }
}
```

## Going Forward
* The hopper sometimes jams when a large quantity of Skittles is added. This is because the agitator that helps the Skittles feed into the indexer is not very powerful. A slightly modified agitator assembly coupled with a larger motor could handle larger volumes of Skittles.
* Instead of serving it's own web-page, the Huzzah could instead make POST requests to a publicly hosted server. This server could be coded to handle POST requests from the Huzzah and keep track of the counts. This way, the counts could be accessed from anywhere, not just within the local network of the Huzzah.
* The sorting cups have to fit within the radius of the distribution chute. Because of this, they have to be fairly small. If the chute was lengthened, the cups could increase in diameter and handle more Skittles.

