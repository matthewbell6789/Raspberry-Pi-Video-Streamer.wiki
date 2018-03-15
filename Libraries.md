This project utilizes several libraries, four internal libraries as part of Python 3.6, and two external libraries. This section will go over the parts of each library that are used in the Python code.

# Internal Libraries
## socket

The socket library is used for as a low-level network interface.

From the socket library, the programs use the functions:

listen()

send()

recv()

connect()

The program also uses the objects:

accept() - Accept a connection. The socket must be bound to an address and listening for connections. The object returns (_conn_, _address_) where _conn_ is a socket object about to send and receive connections and _address_ is the address bound to the socket at the other end of the connection.

bind(_address_) - Bind the socket to the _address_. 

socket.connect(_address_) - Connect to a remote socket at _address_.

## gzip

From the gzip library, the programs use the functions:

compress()

decompress()

open()

write()

## base64

From the base64 library, the programs use the functions:

decodebytes()

encodebytes()

## sys

From the sys library, the programs use the function:

getsizeof()


# External Libraries
## picamera

Form the picamera library, the programs use the function:

capture()

## Pillow

From the Pillow library, the programs use the function:

 open()

show()