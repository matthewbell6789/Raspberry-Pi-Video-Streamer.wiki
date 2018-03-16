My added value to this project is the coding of the server.py and client.py files. To create the files I first played around with each of the libraries I used in order to get a better understanding of how the objects, methods and functions I used from them worked.

# Learning the Libraries

### Picamera

The first library I tested was the picamera library. I used this library to take a picture using the Raspberry Pi V2 Camera Module. I wanted to be able to chose the type of image file I was creating, the resolution of the camera, and the compression, where applicable. This lead me to the _picamera.capture()_ function. With this function I was able to store images as .jpeg, chose a custom resolution and pick the quality of the .jpeg's encoding. Being able to chose the resolution and the quality of the encoding were critical in keeping the size of the .jpeg small.

## Base64

The second library I worked with was the base64 encoder library. I based my usage of the base64 library on an example I found online.[1] The example showed how to take a stored image and convert it into an encoded string and then decode the string and write the data to a new file. I used a similar method for encoding and decoding in my programs, but instead of using _base64.encodestring()_ and _base64.decodestring()_, I used _base64.encodebytes()_ and _base64.decodebytes()_ because they had been updated in the library.

## gzip

The next library I used was the gzip library. There are several good examples of how to use the gzip library as part of the Python documentation. [2] I used the functions _compress()_, _decompress()_ and _open()_ in my programs. All three of these function were used somewhere in the gzip examples, and I used them in a similar way in my code.

## socket

The next library I worked with was the socket library. The socket library is quite extensive and it took me quite a while to comb through it and find all the function I needed. I found an example online that helped clarify how the library worked. [3] I was having trouble figuring out how to format the _address_ arguments for the _bind()_ and _connect()_ methods. The example was extremely helpful in clarifying how to format the _address_. 

## sys

I used the sys library for the function _getsizeof()_ becuase when I first started trying to transmit images using the socket library I was sending too big of files and need to know exactly how big the files were that were being both send and received.

## Pillow

I finally used the Pillow library to display the image sent to the computer running the client.py file. The Pillow library has great documentation and I was easily able to figure our how to use the _open()_ and _show()_ functions in order to display the image received by the computer

# Writing server.py and client.py

## References

[1] https://code.tutsplus.com/tutorials/base64-encoding-and-decoding-using-python--cms-25588

[2] https://docs.python.org/3.6/library/gzip.html#module-gzip

[3] https://raspberrypi.stackexchange.com/questions/13425/server-and-client-between-pc-and-raspberry-pi
