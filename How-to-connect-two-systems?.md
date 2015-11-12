In this example I'll show you how to connect Zendesk with LeanKit using **c-534.io** platform.

Thanks to this integration you'll be able to get all of your tickets from Zendesk and create 1 card in LeanKit for every ticket.

In order to create this integration on your **c-534.io** account you'll need to create one microservice.

What you'll need to proceed:
* **c-534.io** account
* **Zendesk** account with at least one ticket created
* **LeanKit** account

Let's start!

### 1. How to create a microservice.

1. Login to your **c-534.io** account.
1. On the left sidebar click "Microservices".
![](https://github.com/C-534/documentation/blob/master/images/01_new_microservice.png)
1. 
3. W polu "Microservice name" wpisujemy nazwę naszego procesu np. "Create ticket with create card". 

4. W polu "Input connector settings" wybieramy konektor wejściowy np. "Zendesk, v1.0". 

5. Uzupełniany konfiguracje w formacie json.

6.  W polu "output connector settings" wybieramy konektor wyjściowy np. "Leankit Kanban, v1.0". 

7. Uzupełniany konfiguracje w formacie json. 

8. Klikamy w przycisk "Save & Exit".

9. Na liście odnajdujemy nasz mikroserwis i klikamy w jego nazwę.

10. Przechodzimy na zakładkę "Tranformations", gdzie piszemy kod transformacji w języku python. 
   
11. Klikamy przycisk "Save" i pózniej "Run". 
            * Istnieje możliwość uruchomienia mikro serwisu klikając ikonę play na liście przy stworzonym mikro serwisie.
        
### 2. Wynik uruchomienia.
Wynik uruchomienia procesu można zobaczyć klikając w zakładkę "Monitoring", a następnie w zakładkę "Logs". Z listy dostępnych mikro serwisów wybieramy stworzony wcześniej mikro serwis i klikamy przycisk "Search". Wynik uruchomienia procesu jest także dostępny w kolumnie "Result" lub w zakładce "Logs" po kliknięciu w nazwę naszego mikro serwisu na liście wszystkich mikro serwisów.


### 3. Przykład zestawionego mikro serwisu.

<https://github.com/C-534/examples/blob/master/zendesk/leankit/create_ticket_with_create_card.json>