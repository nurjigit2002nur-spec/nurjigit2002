import tkinter as tk
from tkinter import ttk, messagebox
import socket
import threading
import json
import time
from datetime import datetime
import requests
import platform
import psutil
import geocoder
from geopy.geocoders import Nominatim
import sys

class ChildApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Детское приложение")
        self.root.geometry("400x600")
        
        # Конфигурация подключения
        self.server_host = '127.0.0.1'
        self.server_port = 65432
        self.socket = None
        self.connected = False
        
        # Данные ребенка
        self.child_name = "Ребенок"
        self.location_interval = 30  # секунд
        
        # Настройка интерфейса
        self.setup_ui()
        
        # Подключение к серверу
        self.connect_to_server()
    
    def setup_ui(self):
        # Основной контейнер
        main_frame = ttk.Frame(self.root, padding="20")
        main_frame.grid(row=0, column=0, sticky=(tk.W, tk.E, tk.N, tk.S))
        
        # Заголовок
        title_label = ttk.Label(main_frame, text="👶 Детское приложение", 
                               font=('Arial', 14, 'bold'))
        title_label.grid(row=0, column=0, pady=(0, 20))
        
        # Статус подключения
        self.status_label = ttk.Label(main_frame, text="Статус: Отключено", 
                                     foreground='red')
        self.status_label.grid(row=1, column=0, pady=(0, 10))
        
        # Ввод имени
        name_frame = ttk.Frame(main_frame)
        name_frame.grid(row=2, column=0, pady=(0, 10), sticky=(tk.W, tk.E))
        
        ttk.Label(name_frame, text="Имя ребенка:").grid(row=0, column=0, padx=(0, 10))
        self.name_entry = ttk.Entry(name_frame, width=20)
        self.name_entry.grid(row=0, column=1)
        self.name_entry.insert(0, "Ребенок")
        
        ttk.Button(name_frame, text="Сохранить", 
                  command=self.update_name).grid(row=0, column=2, padx=(10, 0))
        
        # Информация об устройстве
        info_frame = ttk.LabelFrame(main_frame, text="Информация об устройстве", padding="10")
        info_frame.grid(row=3, column=0, pady=(0, 10), sticky=(tk.W, tk.E))
        
        self.info_text = tk.Text(info_frame, height=6, width=40)
        self.info_text.grid(row=0, column=0)
        self.update_device_info()
        
        # Кнопка аварийного сигнала
        self.emergency_btn = ttk.Button(main_frame, text="🚨 SOS - Аварийный сигнал", 
                                       command=self.send_emergency,
                                       style='Emergency.TButton')
        self.emergency_btn.grid(row=4, column=0, pady=10)
        
        # Кнопка отправки местоположения
        ttk.Button(main_frame, text="📍 Отправить местоположение", 
                  command=self.send_location).grid(row=5, column=0, pady=5)
        
        # Кнопка сообщения
        ttk.Button(main_frame, text="💬 Отправить сообщение", 
                  command=self.send_message).grid(row=6, column=0, pady=5)
        
        # Журнал
        log_frame = ttk.LabelFrame(main_frame, text="Журнал", padding="10")
        log_frame.grid(row=7, column=0, pady=(10, 0), sticky=(tk.W, tk.E, tk.N, tk.S))
        
        self.log_text = tk.Text(log_frame, height=8, width=40)
        self.log_text.grid(row=0, column=0)
        
        scrollbar = ttk.Scrollbar(log_frame, orient="vertical", command=self.log_text.yview)
        scrollbar.grid(row=0, column=1, sticky=(tk.N, tk.S))
        self.log_text.configure(yscrollcommand=scrollbar.set)
        
        # Конфигурация расширения
        main_frame.columnconfigure(0, weight=1)
        main_frame.rowconfigure(7, weight=1)
        
        # Стиль для аварийной кнопки
        style = ttk.Style()
        style.configure('Emergency.TButton',
                       font=('Arial', 12, 'bold'),
                       foreground='white',
                       background='#e74c3c')
        style.map('Emergency.TButton',
                 background=[('active', '#c0392b')])
        
        # Бинды
        self.root.protocol("WM_DELETE_WINDOW", self.on_closing)
        
        # Автоматическая отправка местоположения
        self.start_auto_location()
    
    def update_device_info(self):
        # Получение информации об устройстве
        try:
            battery = psutil.sensors_battery()
            battery_percent = battery.percent if battery else "Неизвестно"
            
            info = f"""Система: {platform.system()} {platform.release()}
Процессор: {platform.processor()[:30]}...
Память: {psutil.virtual_memory().percent}% используется
Батарея: {battery_percent}%
IP адрес: {self.get_ip_address()}"""
            
            self.info_text.delete(1.0, tk.END)
            self.info_text.insert(tk.END, info)
            
        except Exception as e:
            self.info_text.insert(tk.END, f"Ошибка получения информации: {e}")
    
    def get_ip_address(self):
        try:
            response = requests.get('https://api.ipify.org?format=json', timeout=5)
            return response.json()['ip']
        except:
            return "Не удалось получить"
    
    def get_current_location(self):
        """Получение текущего местоположения"""
        try:
            # Используем geocoder для получения местоположения по IP
            g = geocoder.ip('me')
            
            if g.ok:
                latitude = g.latlng[0]
                longitude = g.latlng[1]
                
                # Получаем адрес по координатам
                try:
                    geolocator = Nominatim(user_agent="parent_control_app")
                    location = geolocator.reverse(f"{latitude}, {longitude}")
                    address = location.address if location else "Адрес не определен"
                except:
                    address = f"Координаты: {latitude}, {longitude}"
                
                # Получаем уровень батареи
                battery = psutil.sensors_battery()
                battery_percent = battery.percent if battery else None
                
                return {
                    'latitude': latitude,
                    'longitude': longitude,
                    'address': address[:200],  # Ограничиваем длину адреса
                    'battery': battery_percent,
                    'timestamp': time.time()
                }
                
        except Exception as e:
            self.log_message(f"Ошибка получения местоположения: {e}")
        
        return None
    
    def connect_to_server(self):
        try:
            self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            self.socket.connect((self.server_host, self.server_port))
            self.connected = True
            
            # Отправка информации о ребенке
            child_info = {
                'name': self.child_name,
                'device_info': platform.platform()
            }
            self.socket.send(json.dumps(child_info).encode('utf-8'))
            
            self.status_label.config(text="Статус: Подключено", foreground='green')
            self.log_message("Подключено к родительскому приложению")
            
            # Запуск потока для приема сообщений
            receive_thread = threading.Thread(target=self.receive_messages)
            receive_thread.daemon = True
            receive_thread.start()
            
        except Exception as e:
            self.status_label.config(text="Статус: Ошибка подключения", foreground='red')
            self.log_message(f"Ошибка подключения: {e}")
            
            # Попытка переподключения через 5 секунд
            self.root.after(5000, self.connect_to_server)
    
    def receive_messages(self):
        while self.connected:
            try:
                data = self.socket.recv(1024).decode('utf-8')
                if not data:
                    self.connected = False
                    self.status_label.config(text="Статус: Отключено", foreground='red')
                    break
                    
                message = json.loads(data)
                
                if message['type'] == 'emergency_alert':
                    self.handle_emergency_alert(message['data'])
                elif message['type'] == 'request_location':
                    self.send_location()
                    
            except json.JSONDecodeError:
                continue
            except Exception as e:
                self.log_message(f"Ошибка получения сообщения: {e}")
                if self.connected:
                    self.connected = False
                    self.status_label.config(text="Статус: Отключено", foreground='red')
                break
    
    def send_location(self):
        if not self.connected:
            self.log_message("Нет подключения к серверу")
            return
        
        location = self.get_current_location()
        if location:
            try:
                message = {
                    'type': 'location',
                    'data': location
                }
                self.socket.send(json.dumps(message).encode('utf-8'))
                self.log_message("Местоположение отправлено")
            except Exception as e:
                self.log_message(f"Ошибка отправки местоположения: {e}")
                self.connected = False
                self.status_label.config(text="Статус: Отключено", foreground='red')
        else:
            self.log_message("Не удалось получить местоположение")
    
    def send_emergency(self):
        if not self.connected:
            messagebox.showwarning("Нет подключения", "Нет подключения к родительскому приложению")
            return
        
        # Получаем текущее местоположение
        location = self.get_current_location()
        
        emergency_data = {
            'message': 'Ребенок активировал аварийный сигнал!',
            'location': location['address'] if location else 'Местоположение неизвестно',
            'timestamp': time.time()
        }
        
        try:
            message = {
                'type': 'emergency',
                'data': emergency_data
            }
            self.socket.send(json.dumps(message).encode('utf-8'))
            self.log_message("Аварийный сигнал отправлен")
            
            # Показать подтверждение
            messagebox.showwarning("SOS", "Аварийный сигнал отправлен родителям!")
            
        except Exception as e:
            self.log_message(f"Ошибка отправки аварийного сигнала: {e}")
    
    def send_message(self):
        if not self.connected:
            messagebox.showwarning("Нет подключения", "Нет подключения к родительскому приложению")
            return
        
        # Создать окно для ввода сообщения
        message_window = tk.Toplevel(self.root)
        message_window.title("Отправить сообщение")
        message_window.geometry("300x200")
        
        ttk.Label(message_window, text="Введите сообщение:").pack(pady=10)
        
        message_text = tk.Text(message_window, height=5, width=30)
        message_text.pack(pady=10)
        
        def send():
            message = message_text.get(1.0, tk.END).strip()
            if message:
                try:
                    msg_data = {
                        'type': 'message',
                        'data': message
                    }
                    self.socket.send(json.dumps(msg_data).encode('utf-8'))
                    self.log_message(f"Сообщение отправлено: {message[:30]}...")
                    message_window.destroy()
                except Exception as e:
                    self.log_message(f"Ошибка отправки сообщения: {e}")
        
        ttk.Button(message_window, text="Отправить", command=send).pack(pady=10)
    
    def handle_emergency_alert(self, alert_data):
        self.log_message("🚨 Получен аварийный сигнал от родителя!")
        
        # Показать всплывающее окно
        messagebox.showwarning("Аварийный сигнал!", 
                              f"{alert_data['message']}\n"
                              f"Время: {datetime.fromtimestamp(alert_data['timestamp']).strftime('%H:%M:%S')}")
    
    def update_name(self):
        new_name = self.name_entry.get().strip()
        if new_name:
            self.child_name = new_name
            self.log_message(f"Имя изменено на: {new_name}")
    
    def start_auto_location(self):
        """Автоматическая отправка местоположения"""
        if self.connected:
            self.send_location()
        
        # Повторять каждые X секунд
        self.root.after(self.location_interval * 1000, self.start_auto_location)
    
    def log_message(self, message):
        timestamp = datetime.now().strftime("%H:%M:%S")
        self.log_text.insert(tk.END, f"[{timestamp}] {message}\n")
        self.log_text.see(tk.END)
        print(f"[CHILD] {message}")
    
    def on_closing(self):
        self.connected = False
        if self.socket:
            self.socket.close()
        self.root.destroy()

def main():
    root = tk.Tk()
    app = ChildApp(root)
    root.mainloop()

if __name__ == "__main__":
    main()bash
python parent_app.py
