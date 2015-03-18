##Funktioner

**Skapa funktioner som tar (minst) 2 argument**

```ruby
def add(tal1: , tal2:)

end
```


**Anropa en funtion med minst 2 argument**

```ruby
def add(tal1: , tal2:)

end

add(tal1: 3, tal2: 5)
```


**Returnera värden från funktioner**
```ruby
def add(tal1: , tal2:)
	result = tal1 + tal2
	return result
end
```



**Spara det som returneras från en funktion i en variabel**

```ruby
def add(tal1: , tal2:)
result = tal1 + tal2
return result
end
```

```ruby
banan=add(tal1: 3, tal2: 5)
```

##Variabler

**Skapa och ändra på variabler**

```ruby
a = 3
a += 1
```


##Villkor

**Samtliga jämförelseoperatorer**

```ruby
>,	 <,	 >=,	 <=,	 !=,	 ==
```

**Förstå hur villkor utvärderas till true/false**

```ruby
1 < 6 #=> true
1 > 6 #=> false
```

**Använda while**

```ruby
i=0
while i < 4
puts i

end
```

##If-satser

**Använda alla if, elsif, else satser**

```ruby
Name = “bosse”
if name == “bosse”

elsif name ==“daniel”

else

end
```

##Listor/array

**Iterera över en lista och göra något med varje sak i listan**

```ruby
letters = [“a”, “b”, “c”]
letters.each do |letter|
    puts letter.upcase
end
```

**Använda index för kolla på värdet på en position**

```ruby
letters [2]#=>singular “c”

.each_with_index|letter.i|
```

**Lägga till/ ta bort ur lista**

```ruby
letters << “d"
letters.insert(0, "x")

letters.delete_at(2)
letters.pop
letters.shift
```

