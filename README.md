# 🛡️ Задача: Расшифровать благодарность / Mission: Decode the Gratitude
 
Приветствуем отборочную комиссию правительственной стипендии РФ. Как будущий студент в сфере информационной безопасности, я считаю, что шифрование и головоломки — это сердце цифрового мира.
 
Welcome to the selection committee of the Russian Government Scholarship. As an aspiring Information Security student, I believe that encryption and puzzles are the heart of the digital world.
 
### 🔐 Зашифрованный текст / Ciphertext (Morse Code):
```text
..- . ... -.-. / ... . .-.. . -.-. - .. --- -. / -.-. --- -- -- .. - - . . -- / - .... .- -. -.- / -.-- --- ..-
```
 
### 🐍 Скрипт декодера на Python / Python Decoder Script
Вы можете запустить следующий код на Python, чтобы расшифровать скрытое сообщение / You can run the following Python code to decrypt the hidden message:
 
```python
MORSE_CODE_DICT = {
    '.-': 'A', '-...': 'B', '-.-.': 'C', '-..': 'D', '.': 'E', '..-.': 'F',
    '--.': 'G', '....': 'H', '..': 'I', '.---': 'J', '-.-': 'K', '.-..': 'L',
    '--': 'M', '-.': 'N', '---': 'O', '.--.': 'P', '--.-': 'Q', '.-.': 'R',
    '...': 'S', '-': 'T', '..-': 'U', '...-': 'V', '.--': 'W', '-..-': 'X',
    '-.--': 'Y', '--..': 'Z', '/': ' '
}
 
def decode_morse(cipher):
    words = cipher.split(' / ')
    decoded_message = []
    for word in words:
        chars = word.split(' ')
        decoded_word = ''.join(MORSE_CODE_DICT.get(ch, '') for ch in chars)
        decoded_message.append(decoded_word)
    return ' '.join(decoded_message)
 
cipher_text = "..- . ... -.-. / ... . .-.. . -.-. - .. --- -. / -.-. --- -- -- .. - - . . -- / - .... .- -. -.- / -.-- --- ..-"
print(f"[+] Decrypted Message: {decode_morse(cipher_text)}")
```
 
---
👤 **Candidate:** Aya Nafati  
🎯 **Target Track:** Information Security / Cyber Security (Bachelor's Degree)
 
 
--
park Eya NEFFETI
Sent from Mail
