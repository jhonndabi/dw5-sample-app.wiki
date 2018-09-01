### Section 4.2.1

##### 1) Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute the analogous quantities.)

```
2.5.1 :001 > city = "Guarapuava"
 => "Guarapuava" 
2.5.1 :002 > state = "Paraná"
 => "Paraná"
```

##### 2) Using interpolation, print (using puts) a string consisting of the city and state separated by a comma and a space, as in “Los Angeles, CA”.

```
2.5.1 :003 > puts "#{city}, #{state}"
Guarapuava, Paraná
 => nil 
```

##### 3) Repeat the previous exercise but with the city and state separated by a tab character.

```
2.5.1 :004 > puts "#{city}\t#{state}"
Guarapuava	Paraná
 => nil 
```

##### 4) What is the result if you replace double quotes with single quotes in the previous exercise?

The interpolation doesn't work, and the 'backslashe t' is considered as literal.

```
2.5.1 :005 > puts '#{city}\t#{state}'
#{city}\t#{state}
 => nil
```

### Section 4.2.1

##### 1)