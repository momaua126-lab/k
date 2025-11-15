print("Hello World")
print('set your budget')
print('\n [high', 'medium', 'low]')
user =  input(':')
us1='high'
us2='medium'
us3='low'
cars = 'bugatti ferrari ,bmw ,avalon,camry,corolla,cressida,suzuki,h1'
adjactives = 'High value, beautiful and fast, medium value, speed, and beauty, Low value, speed, and beauty'
adj1 = '[high value, beautiful and fast]'
adj2 = '[medium value, speed, and beauty]'
adj3 = '[low value, speed, and beauty]'

user1 = '[bugatti], [ferrari] ,[bmw]'
user2 = '[avalon] , [camry] ,[coroll]'
user3 = '[suzuki] [cressida],[h1]'

if user == us1:
    print(str(user1)+' Their characteristics '+ str (adj1) )
elif user == us2:
    print( str(user2)+  ' Their characteristics ' + str (adj2 ))
elif user == us3:
    print( str(user3)+  'Their characteristics ' + str (adj3))
else:
    print('sorry,an error occured,please enter the correct information')
