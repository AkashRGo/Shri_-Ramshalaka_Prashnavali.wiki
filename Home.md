Welcome to the Shri_-Ramshalaka_Prashnavali wiki!
`text= '''Su Pra Oo Bi Ho Mu Ga Ba Su Nu Bi Gha Dhi Ee Da
         Ra Ru Pha Si Si Rahin Bas Hi Mun La Na La Ya Na Ahm
         Suj So Ga Su Ku Ma Sa Ga Ta Na Ee La Dha Be No
         Tya Ra Na Ku Jo Ma Ri Ra Ra Aa Ki Ho Sun Ra Ya
         Pu Su Tha Si Je Ee Ga Ma* Sun Ka Re Ho Sa Sa Ni
         Ta Ra Ta Ra Sa Hun Ha Ba Ba Pa Chi Sa Hin Sa Tu
         Ma Ka Aa Ra Ra Ma Mi Mee Mha Aa Ja Hoo Hin Aa Aa
         Ta Ra Re Ri Hya Ka Pha Kha Joo Ee Ra Raa Poo Da La
         Ni Ko Jo Go Nn Mu Ji Yun Ne Mani Ka Ja Pa Sa La
         Hi Ra Mi Sa Ri Ga Da Nmu Kha Ma Khi Ji Ma Ta Jum
         Sin Kha Nu Na Ko Mi Nij Ark Ga Dhu Dha Su Ka Sa Ra
         Gu Ba Ma Aa Ri Ni Ma La Aa Na Dha Ti Na Ka Bha
         Na Pu Va Aa Aa Ra La Aa Ae Tu Ra Na Nu Vai Tha
         Si Hun Su Mha Raa Ra Sa Sa Ra Ta Na Kh Aa Ja Aa
         Ra Aa Aa La Dhi Aa Ri Aa Hoo Hin Kha Joo Ee Raa Re'''

# splitting the textsyllables= text.split()

#To start from anywhere we want
pos= int(input('Enter your starting position:' ))

sent=[syllables[i] for i in range(pos, 0, -9)] #backward loop to start from the given position

chop=[syllables[j] for j in range(pos, len(syllables), 9)] #forward loop till the end

sent= sent[::-1][:-1] + chop  #reversing the sent list to start the chopayi in the right order

#checking values
print(sent)
print(' '.join(sent))

# New Section`
