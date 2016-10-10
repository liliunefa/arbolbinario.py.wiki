Welcome to the arbolbinario.py wiki!
#ORLANDO ORTEGAS
#ARISAY
#LILIANA MORENO
#GRUPO B
replit.com/DaSb
class Nodo:
	def __init__(self,valor):
		self.info = valor
		self.hizq = None
		self.hder = None

class arbolb:
	def __init__(self):
		self.__raiz = None
	
	
	def insertar(self,valor,raiz=None):
	
		if(raiz==None):
			if(self.__raiz==None):
				self.__raiz=Nodo(valor)
				return
				
			
			raiz = self.__raiz
				
		if (valor < raiz.info):
		
			if(raiz.hizq==None):
				nodo=Nodo(valor)
				raiz.hizq=nodo
				
			else:
				self.insertar(valor,raiz.hizq)
				
		else:
			if(raiz.hder==None):
				nodo=Nodo(valor)
				raiz.hder=nodo
				
			else:
				self.insertar(valor,raiz.hder)

	def preorden(self,raiz=None):
		if(raiz==None):
			if(self.__raiz==None):
				return
			raiz= self.__raiz
		
		print raiz.info
		if(raiz.hizq!=None):
			self.preorden(raiz.hizq)
		if(raiz.hder!=None):
			self.preorden(raiz.hder)

	def inorden(self,raiz=None):
		if(raiz==None):
			if(self.__raiz==None):
				return
			raiz= self.__raiz
		
		
		if(raiz.hizq!=None):
			self.inorden(raiz.hizq)
			
		print raiz.info
                
		if(raiz.hder!=None):
			self.inorden(raiz.hder)


	def postorden(self,raiz=None):
		if(raiz==None):
			if(self.__raiz==None):
				return
			raiz= self.__raiz
		
		
		if(raiz.hizq!=None):
			self.postorden(raiz.hizq)
		if(raiz.hder!=None):
			self.postorden(raiz.hder)
			
		print raiz.info


#tipo de nodos
	def tipo_nodo(self, valor, raiz=None):
		h=0		
		if(raiz==None):
			
			if(self.__raiz==None):
				return None
			raiz = self.__raiz
			
		padre = raiz
		if(valor==self.__raiz.info):
			return "nodo raiz"
				
		if(valor < padre.info):	
			if(padre.hizq!=None):
				if(padre.hizq.info==valor):
					if(padre.hizq.hizq==None and padre.hizq.hder==None):
						return "nodo hoja izq"
					return "rama izq"
		
			
					 
				h=self.tipo_nodo(valor, padre.hizq)	
			
		else:
			if(padre.hder!=None):
				if(padre.hder.info==valor):
					if(padre.hder.hder==None and padre.hder.hizq==None):
						return "nodo hoja derecha"
					return "rama derecha"
		
			
						
				h=self.tipo_nodo(valor, padre.hder)

		if (h==0):
			return "nodo no existe"

		return h

#nro de hojas
	def nro_hojas(self, nodo=None, cont=0):
		if (nodo==None):
			if  (self.__raiz==None):
				return None

			padre = self.__raiz 
		else:
			padre = nodo 
		if (padre.hizq==None and padre.hder==None):		
			return cont + 1 
		if (padre.hizq!=None):
			cont = self.nro_hojas(padre.hizq, cont)
		if (padre.hder!=None):
			cont = self.nro_hojas(padre.hder, cont)
		return cont

# hermano
	def hermano(self,valor,nodo=None):
		if (nodo==None):
			if (self.__raiz==None):
				return "arbol vacio"
			if (valor==self.__raiz.info):
				return "el nodo es la raiz"
			padre=self.__raiz
		else:
			padre=nodo
				
		if(valor<padre.info):
				
			if(padre.hizq!=None):
				if(valor==padre.hizq.info):
					if(padre.hder!=None):
						return padre.hder.info, "hermano derecho"
					return "no tiene hermano"
					
				return self.hermano(valor,padre.hizq)
			return "el nodo no existe"
					
		if(valor>padre.info):
			
			if(padre.hder!=None):
				if (padre.hder.info==valor):
					if (padre.hizq!=None):
						return padre.hizq.info, "hermano izquierdo"
					return "no tiene hermano"
				return self.hermano (valor, padre.hder)
			return "nodo no existe"

				
a=arbolb()
a.insertar(4)
a.insertar(2)
a.insertar(7)
a.insertar(5)
"""
a.insertar(8)
a.insertar(9)
a.insertar(3)
a.preorden()
"""
print(a.tipo_nodo(1))
print(a.nro_hojas())
print(a.hermano(2))




	
		


