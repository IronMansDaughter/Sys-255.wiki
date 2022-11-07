    import pickle
import sys
import pwnedpasswords



# The password list - We start with it populated for testing purposes
entries = {'yahoo': {'username': 'johndoe', 'password': 'cus#u%S tu', 'url': 'https://www.yahoo.com'},
           'google': {'username': 'johndoe', 'password': '`q$$( #tABCD^ %fu#*W  t', 'url': 'https://www.google.com'}}

# The password file name to store the data to
password_file_name = "PasswordFile.pickle"
# The encryption key for the caesar cypher
encryption_key = 16

menu_text = """
What would you like to do:
1. Open password file
2. Add an entry
3. Lookup an entry
4. Save password file
5. Quit program
6. Print dictionary for testing
7. Let's check your password
8. Create a Secure Password
Please enter a number (1-8)"""


def password_encrypt(unencrypted_message, key):
    """Returns an encrypted message using a caesar cypher

    :param unencryptedMessage (string)
    :param key (int) The offset to be used for the caesar cypher
    :return (string) The encrypted message
    """
    result_string = ''
    min_limit = 32
    max_limit = 126
    for character in unencrypted_message:
        value = ord(character) - min_limit + key
        value = value % (max_limit - min_limit + 1)
        value = value + min_limit
        result_string = result_string + chr(value)
    return result_string

def password_decrypt(encrypted_message, key):
    """Returns a decrypted message.

    :param encrypted_message (string):
    :param key (int) The offset that was used to encrypt the message
    :return (string): The decrypted message
    """

    return password_encrypt(encrypted_message, -key)

# Here it subtracts the key in order to decrypt it and in class we talked about how if we just reversed everything then it would go the other way in the cipher and dycrpt it.

def load_password_file():
    """Loads a password file.  The file must be in the same directory as the .py file

    :param file_name (string) The file to load.  Must be a pickle file in the correct format
    """
    try:
        global entries, encryption_key
        entries, encryption_key = pickle.load(open(password_file_name, "rb"))
    except:
        print("So sorry, the current password file wasn't funcitoning properly, please try again.")
        save_password_file()
    

# This imports the file inorder for the program to use it.

def save_password_file():
    """Saves a password file.  The file will be created if it doesn't exist.

    :param file_name (string) The file to save.
    """
    pickle.dump((entries, encryption_key), open(password_file_name, "wb"))
# What is dump, I don't understand.
# This link could help me understand in the future: https://champlain.instructure.com/courses/1839466/pages/dictionary-video?module_item_id=85439103


def add_entry():
    """Adds an entry with an entry title, username, password and url

    Includes all user interface interactions to get the necessary information from the user
    """
    # Fill in your code here
    
    title = input("What is the title's name: ")
    username = input("What is your username: ")
    password = input("What password would you like to use: ")
    url = input("What is the website's URL address: ")

    entry1 = {}
    entry1['username'] = username
    entry1['password'] = password_encrypt(password, encryption_key)
    entry1['url'] = url
    

    entries[title] = entry1

    
    
    
#Here I tried to add the bing title entry with the username, katie, and all her info she needs to keep stored.


def print_entry():
    """Asks the user for the name of the entry and prints all related information in a pretty format. Includes all information about an entry.
    """
    print("Which entry do you want to lookup the information for?")
    for key in entries:
        print(key)

    search = input('Enter entry name: ')

    print("USERNAME:")
    print(entries[search]['username'])
    print("PASSWORD:")
    print(entries[search]['password'])
    print("URL:")
    print(entries[search]['url'])
    

    
    
#It kept saying entry wasn't being used, so I returned it and that seemed to dismiss the error at hand.

def password_check():
    """Check to see how many times a passowrd has been leaked. 
    """
    print("Let's see how many times your passwords has been in a data leak!")
    check = input("What is your Password? ")
    print("Your password has been leaked this many times:")
    leaked = (pwnedpasswords.check(check))
    print(leaked)
    if leaked > 100:
        print("It seems your password has been leaked too many times and it is suggested that you go back to the menu and select 8 in order to create a more secure password.")

def create_password():
    """Helps the user create a secure password and checks to see how many times the new password has been leaked.
    """
    print("Let's create a password using a set of rules.")
    print("The Password you create must be at least 10 characters long.")
    word1 = input("Please enter a word: ")
    number1 = input("Enter a number between 1-9: ")
    word2 = input("Please enter another word or phrase: ")
    special = input("Enter a special character: ")
    number2 = input("Lastly, enter a digit: ")
    
    result = word1 + number1 + word2 + special +number2
    if len(result) >= 10:
        print("Great job! Here's your new password")
        print(result)
        print("Your password has been leaked this many times:")
    print(pwnedpasswords.check(result))
    if len(result) < 10:
        print("Sorry your passwoord is too short, please try creating another password that is longer!")
        create_password()

#If want to have a section where the user can look up their password adn see if it has ever been leaked before and how many time. I would need to learn how to us the the imported pwnedpasswords and figure out out how to use that feature.

#The second feature I could add could be some rules applying tot heir password creation that they woudl have to meet before their password was able to be created. I would need to learn how to make and appply a set up rules. Then once all those conditions are met, then the password can be set. I could possibly use a set of if statements in order to make the password they created matches the criteria.

# I'll definitely need to do lots of research for this project and may even need to seek extra help to understand everything that is taking place.

def end_program():
    sys.exit()

def print_dictionary():
    print(entries)


menu_dict = {'1': load_password_file,
             '2': add_entry,
             '3': print_entry,
             '4': save_password_file,
             '5': end_program,
             '6': print_dictionary,
             '7': password_check,
             '8': create_password}

while True:
    user_choice = input(menu_text)
    if user_choice in menu_dict and menu_dict[user_choice]:
        menu_dict[user_choice]()
    else:
        print('Not a valid choice')