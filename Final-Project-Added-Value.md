## Sending Larger Files

Starting from where I left off last semester, my first and foremost task was to increase the size of the image file I could send between the server and the client. The issue I was having was that when trying to send a byte string that was too large, usually anything above 3000 bytes, the client.recv() function would not accept that large of a byte string. In order to remedy this I made two major changes. First, instead of using client.send() in the server code i used client.sendall(). By using sendall() the server continues to send data until all the bytes are sent or an error occurs. 

The second major change was to add a loop that would combine all of the transmitted bytes into one file. In order to do this I first had to tell the client how big of a file I was sending. In the server program, before it sends the bytes representing the image file, I use len() to get the size of the bytes string and send that number to the client. Now that client knew the size of the bytes string it was receiving I created a loop which continues to add the sections of the transmitted bytes until the size of bytes str was equal to or slightly larger than it is expecting. Now I was able to send byte strings between the server and client as large as I wanted to.

## Displaying Images

Now that I was able to send larger images between the server and the client I needed a way to display them that was better than simply opening up a picture window for each new image sent. I found a library called Pygame that has been designed for use to create multimedia applications like games. I did not need a lot of interaction but the library is perfect for loading an image into a display window and then refreshing the window to display a new image. The main functions I used to load images and refresh the display are: "pygame.image.load()", "Surface.blit()" and "pygame.display.flip()".



## Optimization

