import re
file = open("data.txt", "r")
text = file.read()
emails = re.findall(r'\S+@\S+', text)
output = open("emails.txt", "w")
for email in emails:
    output.write(email + "\n")
print("emails extracted successfully")
file.close()
output.close()
