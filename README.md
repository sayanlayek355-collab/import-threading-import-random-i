# import-threading-import-random-i
import threading import random import requests  def send_player(i):     payload = {         "id": i,         "skill": random.randint(1,5000)     }      try:         requests.post(             "http://localhost:8080/join",             json=payload,             timeout=1         )     except:         pass  for i in range(10000):     threading.Thread(
