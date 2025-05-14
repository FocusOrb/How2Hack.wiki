4/23/25-Installed Kali on VMWare Fusion. Lets see if I need it later


4/26/25- I installed DVWA on it. So far I've done the low brute force difficulty, and I learned why they don't allow you to make multiple failed password attempts. It's to prevent brute forcing. I'll log medium and high when I get to them.

5/10/25- I'm getting back into learning how this thing works. I've tried medium with the same fuzz (wfuzz  -c -z file,users.txt -z file,/usr/share/wordlists/metasploit/burnett_top_500.txt  -b 'security=medium; PHPSESSID=994d355aa41140e29a0154511a5bfedb' 'http://localhost/DVWA/vulnerabilities/brute/?username=FUZZ&password=FUZ2Z&Login=Login#'). It was noticeably slower this time. 


5/14/25 OTW progress save 4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw (pw for 5)