# Rel-gio_Digital_Python
import tkinter as tk
from tkinter import *
import os
from time import strftime

root = tk.Tk()
root.title("Seu Relógio") # titulo
root.geometry("600x320") # tamanho do relógio
root.maxsize(600,320)  #para manter o tamanho especifico
root.minsize(200, 320)
root.configure(background = '#1d1d1d') # cor de fundo

def get_saudacao():
    nome_usuario = os.getlogin()
    saudacao.config(text='Olá,' + nome_usuario)
def get_data():
    data_atual = strftime('%a, %d %b %Y')
    data.config(text=data_atual)
def get_horas():
    hora_atual = strftime('%H:%M:%S')
    horas.config(text=hora_atual)
    horas.after(1000, get_horas) # para atualizar a cada milisegundo


tela = tk.Canvas(root, width=600, height=60, bg='#1d1d1d', bd=0, highlightthickness=0, relief='ridge')
tela.pack()

saudacao = Label(root, bg='#1d1d1d', fg='#8e27ea', font=('Montserrat',18))
saudacao.pack()
data = Label(root, bg='#1d1d1d', fg='#8e27ea', font=('',16))
data.pack(pady=2)
horas = Label(root, bg='#1d1d1d', fg='#8e27ea', font=('',64, 'bold'))
horas.pack(pady=2)

get_saudacao()
get_data()
get_horas()

root.mainloop()      # mantem a tela aberta ate o usuário ter a intenção de fecha-la
