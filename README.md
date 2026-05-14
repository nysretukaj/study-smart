Funksionalitetet Kryesore
1. Dashboard
Pamja kryesore që shfaq statistika të përgjithshme (numri i lëndëve, orët e studiuara, detyrat e papërfunduara), listën e lëndëve si karta me gradiente ngjyrash, detyrat e fundit dhe sesionet e fundit të studimit.
2. Menaxhimi i Lëndëve
Çdo lëndë ka emër, qëllim orësh studimi dhe ngjyrë gradiente. Ekrani i lëndës tregon progresin e orëve të studiuara vs. qëllimit, detyrat e lidhura dhe historikun e sesioneve.
3. Menaxhimi i Detyrave
Detyrat kanë titull, përshkrim, datë afati (me date picker), prioritet (i ulët / i mesëm / i lartë) dhe lidhje me një lëndë. Mund të shënohen si të kryera me checkbox.
4. Kronometri i Studimit (Foreground Service)
Sesioni i studimit drejtohet nga një Android Foreground Service — kronometri vazhdon të ecë edhe kur aplikacioni është në sfond, me notifikim persistent që tregon kohën (HH:MM:SS). Mbështet Start / Stop / Cancel.
5. Ruajtja Lokale
Të dhënat ruhen me Room Database në tre tabela: Subject, Task, Session. Ngjyrat e lëndës serializohen me TypeConverter të personalizuar.
