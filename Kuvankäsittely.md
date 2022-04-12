# Videokameran kuva tiedostoksi
Seuraavassa koodikatkelmassa on esimerkki siitä, miten Web-kameran kuvasta voidaan tuottaa kuvatiedosto työkalukuvan tallentamiseksi tietokantaan jpg-kuvana.

```Python
# CREATE A STILL PRODUCT IMAGE FROM WEBCAM STREAM
# -----------------------------------------------

# LIBRARIES AND MODULES

# OpenCV for image and video manipulatation
import cv2

# NumPy for array and matrix operations
import numpy

# Dimensions for the video window and the still image
picture_width = 400
picture_height = 300

# Creating a VideoCapture object for the wideo stream from the first Web camera ie unit 0
video_stream = cv2.VideoCapture(0)
 
# Loop until iterrupted by keystroke s -> save
while (video_stream.isOpened()):

    # Capture the stream frame by frame, read() fuction returns true if reading is successfull and a wideo frame
    ret, frame = video_stream.read()

    # Check if capture is successfull
    if ret == True:
        
        # Resize the frame for database use using cubic interpolation
        frame = cv2.resize(frame, (picture_width, picture_height), fx = 0, fy = 0, interpolation = cv2.INTER_CUBIC)
 
        # Display the video frame
        cv2.imshow('Video stream', frame)
     
    # Define key stroke s as the save and exit from video streaming 
    if cv2.waitKey(25) & 0xFF == ord('s'):
        break

# Save the last captured frame as jpg
cv2.imwrite('product.jpg', frame)
print('Kuva tallennetu työhakemistoon nimellä product.jpg')

# Release the video capture object
video_stream.release()

# Read the still image and show it in a new window
still_image = cv2.imread('product.jpg')
cv2.imshow('Still image', still_image)

# Wait for key stroke q to close all open video and picture windows
while True:
    if cv2.waitKey(25) & 0xFF == ord('q'):
        break
 
# Closes all open video or still image windows
cv2.destroyAllWindows()
```
Koodikatkelmassa on käytetty näppäimistön lukemiseen `cv2.waitkey`-funktiota. Sille annetaan parametrina aika, jonka sisällä näppäintä on painettava. Aika on millisekunteja. 25 ms on 0,025 s. Luetun näppäimen **ASCII**-koodin lukemiseen suositellaan käyttäväksi bittimaskia. `0xFF` on 8:n 1-bitin muodostama maski, joka yhdistetään funktion lukemaan näppäinkoodin arvoon biteittäin `JA` (`AND`) operaattorin avulla. Sen symbolina on `&`-merkki. Kirjaimen ASCII-arvo saadaan selville `ord`-funktion avulla.

Videon kuvakehys (frame) on helpointa tallentaa `jpg`-muotoon, koska siinä on sama määrä kanavia kuin Web-kameran kuvavirrassa.

## Väärä kuvakoko
Jos web-kameran kuva näkyy ainoastaan 640 x 480 -koossa, kamera-ajuri ei ole täysin toimiva openCV:n kanssa. Tällöin on kerrottava haluttu resoluutio:

```python
# Create video capture object with predefined dimensions using CAP_DSOW parameter
video_stream = cv2.VideoCapture(0, cv2.CAP_DSHOW)

# Set desired (real) with and height
video_stream.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
video_stream.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)

```

## Jatkokehitys
Edelliseen koodin voisi vielä lisätä kehyksen, joka näkyy videokuvan päällä ja jonka sisään työkalun on tultava ennen still-kuvan ottamista.

