This project utilizes several libraries, four internal libraries as part of Python 3.6, and three external libraries. This section will go over the parts of each library that are used in the Python code.

# Internal Libraries
## socket [1]

The socket library is used for as a low-level network interface. It is used to connect the raspberry pi and computer in order to transmit data.

### From the socket library, the program uses the following object methods:

socket.accept() - Accept a connection. The socket must be bound to an address and listening for connections. The object returns (_conn_, _address_) where _conn_ is a socket object about to send and receive connections and _address_ is the address bound to the socket at the other end of the connection.

socket.bind(_address_) - Bind the socket to the _address_. 

socket.connect(_address_) - Connect to a remote socket at _address_.

socket.listen([_backlog_]) - Enable a server to accept connections. If _backlog_ is specified, it must be at least 0 (if it is lower, it is set to 0); it specifies the number of unaccepted connections that the system will allow before refusing new connections. If not specified, a default reasonable value is chosen.

socket.recv(_bufsize_) - Receive data from the socket. The return value is a bytes object representing the data received. For best match with hardware and network realities, the value of _bufsize_ should be a relatively small power of 2, for example, 4096.

socket.send(_bytes_) - Send data to the socket. The socket must be connected to a remote socket.

socket.sendall(_bytes_) - Send data to the socket. Different from socket.send(), this function continues to send data until all the bytes have been send or an error occurs.

## gzip [2] (only used in midterm)

The gzip module is used as an interface to compress and decompress files.

### From the gzip library, the programs use the functions:

gzip.compress(_data_) - Compress the _data_, returning a bytes object containing the compressed data.

gzip.decompress(_data_) - Decompress the _data_, returning a bytes object containing the uncompressed data.

gzip.open(_filename_, _mode='rb'_) - Open a gzip-compressed file in binary or text mode, returning a file object. The _filename_ argument can be an actual filename (a str or bytes object), or an existing file object to read from or write to. The _mode_ argument can be any of 'r', 'rb', 'a', 'ab', 'w', 'wb', 'x' or 'xb' for binary mode, or 'rt', 'at', 'wt', or 'xt' for text mode. The default is 'rb'.

## base64 [3] (only used in midterm)

The base64 module provides functions for encoding binary data to printable ASCII characters and decoding such encodings back to binary data. 

### From the base64 library, the programs use the functions:

base64.decodebytes(_s_) - Decode the bytes-like object _s_, which must contain one or more lines of base64 encoded data, and return the decoded bytes.

base64.encodebytes(_s_) - Encode the bytes-like object _s_, which can contain arbitrary binary data, and return bytes containing the base64-encoded data.

## sys [4]

The sys module provides access to some variables used or maintained by the interpreter and to functions that interact strongly with the interpreter.

### From the sys library, the programs use the function:

sys.getsizeof(_object_) - Return the size of an _object_ in bytes. The object can be any type of object.

# External Libraries
## picamera [5]

This library provides a pure Python interface to the Raspberry Pi camera module.

### Form the picamera library, the programs calls the picamera.PiCamera() class and uses the function:

picamera.capture(_output_, _resize=None_, _quality=85_) - This function captures an image and stores it in _output_. The _resize_ argument must be a two element tuple that specifies the width and height of the image. The _quality_ argument defines the quality of the jpeg encoder as an integer from 1 to 100. _Quality_ is set at 85 by default.

## Pillow [6] (only used in midterm)

Pillow is a python imaging library. The program uses the _Image_ module to open and load images.

### From the Image module inside the Pillow library, the programs use the functions:

PIL.Image.open(_fp_) - The argument _fp_ is the filename. The function returns an Image object.

Image.show() - Displays the Image object and opens it in the given operating systems default image viewer.

## Pygame [7] (added for final)

Pygame is an open source library in python that can be used to create multimedia applications like games and interactive apps.

### From the Pygame library, the programs use the following functions:

pygame.init() - Initializes the pygame modules.
 
gameDisplay = pygame.display.set_mode(resolution) - Sets the resolution of the display and returns a Surface object set to be called gameDisplay. Surface objects are used to represent images.

pygame.display.set_caption('Python Video Streamer') - Sets the caption on the display.

picture = pygame.image.load('image.jpg') - Loads in the picture and creates a Surface object.

pygame.event.peek() - Looks to see if there are any events in event queue of the input type.

Surface.blit(picture, (0, 0)) - Sets the location of a Surface in the game display.

pygame.display.flip() - Refreshes the game display.


## Library References

[1] https://docs.python.org/3.6/library/socket.html#module-socket

[2] https://docs.python.org/3.6/library/gzip.html#module-gzip

[3] https://docs.python.org/3.6/library/base64.html

[4] https://docs.python.org/3.6/library/sys.html

[5] https://picamera.readthedocs.io/en/release-1.13/index.html

[6] https://pillow.readthedocs.io/en/latest/index.html

[7] https://www.pygame.org/docs/
