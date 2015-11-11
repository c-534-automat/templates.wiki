### Zestawienie przykładowego procesu:
        1. Klikamy w zakładkę "Microservice".

        2. Klikamy w przycisk "New Microservice".

        3. W polu "Microservice name" wpisujemy nazwę naszego procesu np. "Create ticket with create card". 

        4. W polu "Input connector settings" wybieramy konektor wejściowy np. "Zendesk, v1.0" i uzupełniany>    konfiguracje w formacie json.

        5.  W polu "output connector settings" wybieramy konektor wyjściowy np. "Leankit Kanban, v1.0" i uzupełniany konfiguracje w formacie json.

        6. Klikamy w przycisk "Save & Exit". W przypadku poprawnie uzupełnionej konfiguracji powinno nastąpić przekierowanie do listy z mikro serwicamii.

        7. Na liście odnajdujemy nasz mikroserwis i klikamy w jego nazwę.

        8. Przechodzimy na zakładkę "Tranformations", gdzie piszemy kod transformacji w języku python, po czym klikamy przycisk "Save" i "Run". Istnieje możliwość uruchomienia mikro serwisu klikając ikonę play na liście przy stworzonym mikro serwisie.
### Wynik Uruchomienia
Wynik uruchomienia procesu można zobaczyć klikając w zakładkę "Monitoring", a następnie w zakładkę "Logs". Z listy dostępnych mikro serwisów wybieramy stworzony wcześniej mikro serwis i klikamy przycisk "Search". Wynik uruchomienia procesu jest także dostępny w kolumnie "Result" lub w zakładce "Logs" po kliknięciu w nazwę naszego mikro serwisu na liście wszystkich mikro serwisów.

Zestawiony wyżej proces można zobaczyć na stronie: 

<https://github.com/C-534/examples/blob/master/zendesk/leankit/create_ticket_with_create_card.json>