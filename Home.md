 the Morse_Rasberry-py-3b-PortGPIO !!



 #usr/bin/python/kadosh-hub
• # libreriasGPIO y time // GPIO es para puertos / time es para puertos
 • importRPi.GPIOas GPIO
 • importtime
 • # quitar el wariningde los GPIO
 • GPIO.setmode(GPIO.BOARD) 
• GPIO.setwarnings(False)
• #GPIO 7 estado en alto -> luz prendida
 • GPIO.setup(12, GPIO.OUT)  
• GPIO.output(12,True) 
  • # GPIO 11 en estado alto
 • GPIO.setup(16, GPIO.OUT)  
• GPIO.output(16,True)   
• tiempo = 0.5 
• tiempo = 0.5
• #activar led
 • defact(valor): 
• ifvalor==".": 
•  GPIO.output(12,True)   
•  GPIO.output(16,False) 
  • returnvalor
 • #desactivar ledf 
• defdes(valor): 
• if valor=="-": 
•  GPIO.output(12,False)
•  GPIO.output(16,True)
•  returnvalor
• #diccionario morse
• dicmorse= {"a":'.-',"b":'-...',"c":'-.-.',"d":'-..',"e":'.',"f":'..-.',"g":'--.',"h":'....',"i":'..',"j":'.---',"k":'-.-',"l":'...',"m":'--',"n":'-.',"o":'---',"p":'.--.',"q":'--.-',"r":'.-.',"s":'...',"t":'-',"u":'..-',"v":'...-',"w":'.--',"x":'-..-',"y":'.--',"z":'--..'} 
• val=input("ingrese un valor")
• act(val) 
• des(val)
• whileTrue: 
 • act(val) 
 • des(val)  
• val=input("ingrese un valor: ")
 • for k in val:                #recorro el stringde val 
    
• for i in dicmorse:       #recorro el diccionario 
•  if i == k:   # pregunto si el valor es igual algunvalor del diccionario 
•   print(dicmorse[i])  #imprimo el valor del diccionario
 •  val_morse=dicmorse[i] 
•for j in val_morse:    #llamo a las funciones activar secuencia leds
 • act(j) 
• time.sleep(tiempo) 
• des(j)
 • time.sleep(tiempo)
 • #punto un segundo y 3 segundo