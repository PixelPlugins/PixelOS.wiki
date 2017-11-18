There are many ways to make PixelOS apps. They're just raw bin files. I make them in assembly using FASM (flat assembler).

# A Quick Hello App:
1. Download [FASM](http://flatassembler.net/)
2. Extract the zip file in some folder and run FASMW.exe
3. Enter the following code in the editor:

mov ah, 0eh

mov al, 'H'

int 10h

mov al, 'i'

int 10h

mov al, '!'

int 10h

jmp $z

times 512-($-$$) db 0 

4. Save the file somewhere
5. Press run->compile
6. You should see a bin file next to the asm file you saved earlier. That bin file is your app.
7. Install the bin file app following the instructions in the "Installing Apps" section of the readme
8. Boot up pixelos and run the app and it should say "Hi!"