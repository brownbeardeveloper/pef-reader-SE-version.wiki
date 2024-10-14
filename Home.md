# Mer om det här projektet 
Punktskrifts användarna saknar en direkt anpassad läsapplikation för deras behov. Det
skulle underlätta för dem att ha direkt tillgång till alla böcker i punktskriftsformat för att
kunna provläsa innan beställning eller för att läsa direkt digitalt.

Syftet med detta projekt är att utveckla en applikation som främjar läsning bland
punktskrifts användarna. Vi använder oss av pef-filer som redan har formaterats för att
skriva ut tryckta punktskriftspapper.

Utmaningen kommer att vara att skapa en tillgänglighetsvänlig applikation som
punktskrifts användarna kan dra nytta av. Det finns för- och nackdelar med alla beslut som
måste tas när man planerar hur applikationen ska utformas. Till exempel, om man väljer
en datorapplikation, måste man hjälpa användarna att ladda ned programmet och också se
till att applikationen uppdateras till den senaste versionen. Alternativt kan man ha en
webbapplikation som är lätt att dela vidare, men det kan vara lite besvärligt att behöva ha
internet påslaget under själva läsningen.

Fokus kommer att ligga på att ta fram kravspecifikationer som gör det så lättillgängligt
som möjligt för punktskrifts användarna. Det ska även vara möjligt att spara den senaste
positionen i den uppladdade boken för att kunna fortsätta läsningen.

Under utvecklingsprocessen för den digitala punktläsare applikationen prioriterades
tillgängligheten för punktskrifts användarna. Till exempel har menyn placerats
vid sidans fot istället för längst upp i navbaren i syfte att snabbt komma igång med läsning
när man navigerar till uppladdning av fil och läsning. Det finns också genvägar gömda i
navbaren som endast blir synliga när elementen är i fokus via tabbnavigering, men detta
fungerar inte med Firefox och Safari.

Resultatet blev en fullt fungerande webbapplikation som har utvecklats tillsammans med
NVDA (Non-Visual Desktop Access), ett program som möjliggör för blinda och
synskadade att få tillgång till och interagera med Windows-operativsystemet. NVDA är
även gratis att ladda ner från internet. För användare med macOS finns det en inbyggd
funktion i macOS, Boot Camp, som låter dem installera och köra Windows på en separat
partition på sin Mac-dator. När datorn startas om kan användaren välja att starta i antingen
macOS eller Windows.

För närvarande är den digitala punktläsaren, som projektets applikation heter, en
fristående webbapplikation. Detta gör det möjligt att skicka den till externa testare för att
samla in feedback om vad som behöver justeras eller vidareutvecklas.
