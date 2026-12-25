# Overheard at Breakfast (TryHackMe)

- **Room:** [Overheard at Breakfast](https://tryhackme.com/room/hh-overheardatbreakfast-6f01793c)
- **Event:** Hacker Holidays 2026 (Day 6)
- **Topics:** OSINT, Hashing, Base64
- **Level:** Easy

## How I Solved It

1. **Found the email:**
   I read the chat file from the room and found this email address:
   `lambobytelotushotel@gmail.com`

2. **Made the MD5 hash:**
   I used `echo -n` so no extra line gets added, and converted the email into an MD5 hash:
   ```bash
   echo -n "lambobytelotushotel@gmail.com" | md5sum

  ```
   Output:
   `d4a5fc5d3128890778667e24617d7cc0`

3. **Found the profile on Gravatar:**
   I opened `https://gravatar.com/d4a5fc5d3128890778667e24617d7cc0`. It opened a profile named **Lambo** (Byte Lotus Hotel). In the bio, there was a Base64 text:
   `VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9`

4. **Decoded the Base64 text:**
   I decoded that text to get the flag:
   ```bash
   echo -n "VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9" | base64 -d
   ```

## Flag
`THM{REDACTED}`
