Password Cracking:-
![1000078246](https://github.com/user-attachments/assets/29ede3b5-748d-495b-9aae-137f3e3e2c52)
![1000078282](https://github.com/user-attachments/assets/73b89b30-aada-4b66-84e7-44eb7a2c99d5)
![1000078284](https://github.com/user-attachments/assets/0d62206b-ea85-4993-a0a0-dc7012905386)
![1000078286](https://github.com/user-attachments/assets/057a7363-41d9-4f07-9cf8-a98fdd36bcf9)

 Step 1 : open linux change into root user. then use the command " apt install crunch" to install crunch. Step 2 : after installation give the command " crunch - h ".next give the command " crunch 7 7 1234567890 -t esth@@@ -o wordlist-output.txt. Step 3 : next use ls command to list it. Then open the file open wordlist.txt.(it will show the combination of password) Step 4 : command " crunch 3 4 abc " it will give the 3 4 combination of password.
John The ripper:-
![1000078297](https://github.com/user-attachments/assets/9797691b-4e93-4f79-91bd-b281c0dbbe57)
![1000078299](https://github.com/user-attachments/assets/41a89222-5d1e-4894-b8d3-0b1450c7d681)
![1000078301](https://github.com/user-attachments/assets/f6a294aa-1ab8-4ed5-ac85-1d52500b0f70)

step 1 : open notepad in kali linux create a file and save it.Then convert the saved file into zip file and set a password.
step 2 : next open the terminal put the command " man john" to install it.
step 3 : use cd command to change into Desktop. then list it and use the command " zip2john mu.zip>zip_hash.txt".
step 4 : Next " john --format=zip zip_hash.txt" . it will crack the password