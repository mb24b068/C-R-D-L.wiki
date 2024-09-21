Startröhren 

TU – Space Team				  RT-01 [Rakete Triebwerksgesteuertee Landung] 

  

 

Idee 

 

 

1. Pläne 

  

Raketenstruktur 

 

Rumpf Kohlefaser Rohr mit einem Durchmesser von etwa 5-10 cm und einer Länge 		von etwa 1,5-2 Metern  

Stabilisatoren PLA für die Flossen (Stabilisatoren), stabil genug, um die Rakete 		während des Flugs zu stabilisieren 

Triebwerk Kombiniertes Schubtriebwerk, das 1,5 – 2 kW 

  

Landungssystem 

 

Triebwerksgesteuerte Landung Ähnlich wie bei SpaceX kleines 	Rückkehrtriebwerk 	intigriert, dass die Rakete bei der Landung abbremst. 

Verstärkung Struktur der Rakete den Belastungen während der Landung 			standhalten. 

  

2. Steuerung Code 

 

Dieser Code steuert einen [Servo-Motor_01], der die Flossen der Rakete bewegen könnte, um die Flugrichtung zu ändern. 

 

   

  #include <Servo.h> // Für Servomotoren zur Steuerung der Flossen 

   

  Servo servoFlossen; // Definiere einen Servo für die Flossensteuerung 

   

  void setup() { 

    servoFlossen.attach(9); // Servomotor an Pin 9 anschließen 

  } 

   

  void loop() { 

    // Flossenposition ändern 

    for (int pos = 0; pos <= 180; pos += 1) { // Bewege Flossen von 0° bis 180° 

      servoFlossen.write(pos); 

      delay(15); // Warte 15ms für die Servo-Positionierung 

    } 

    for (int pos = 180; pos >= 0; pos -= 1) { // Bewege Flossen von 180° bis 0° 

      servoFlossen.write(pos); 

      delay(15); 

    } 

  }  

 

  

3. Stückliste 

  

Rumpf 		Kohlefaser-Rohr (1,5-2m lang, Ø5-10 cm) 

Flossen 		PLA für die Stabilisatoren 

Triebwerk 		Feststoffraketentriebwerk oder kombinierter Schubtriebwerk 

Steuerung 		Arduino-Board, Servomotoren 

Batterie 		Für Arduino und Servomotoren 

Sensoren 		Gyroskop und Beschleunigungssensoren zur Stabilisierung 

Landungssystem	Rückkehrtriebwerk oder spezielle Halterungen 

  

4. Kostenliste 

  

Kohlenfaser-Rohr 						€ 100 

PLA-Filament Flossen					€ 20-30  

Triebwerk 							€ 200-300 

Arduino Board 						€ 20-30  

Servomotoren 						€ 10-20 / Stück 

Batterie 							€ 10-20  

Sensoren 							€ 30-50  

Sonstiges Zubehör (Kabel, Verbindungselemente, etc.) 	€ 20-30  

  

Gesamtkosten:						€ 400-600  

  

5. Innovation	 

  

Triebwerksgesteuerte Landung Das Rückkehrtriebwerk sollte präzise gesteuert 		werden können, um eine sanfte Landung zu ermöglichen. Eine Kombination 		aus GPS und IMU (Inertial Measurement Unit) könnte dir helfen, die Landung 		zu steuern. 

Modularer Aufbau Gestalte die Rakete so, dass du verschiedene Module einfach 		austauschen oder verbessern kannst. 

Energieeffizienz Überlege, wie du die Energieversorgung und -nutzung optimieren		kannst, um das Gewicht der Rakete zu minimieren. 

  

 
Das Gewicht deiner Rakete mit kombiniertem Schubantrieb (d.h. ein Raketenmotor, der sowohl Schub als auch die Steuerung für die Landung bietet) wird von mehreren Faktoren beeinflusst.  

Faktoren, die das Gewicht beeinflussen 

1. Rumpfmaterial Kohlenfaser: Sehr leicht und stark. Der Rumpf einer Rakete mit 		einem Durchmesser von etwa 5-10 cm und einer Länge von 1,5-2 Metern 		könnte zwischen 200-500 g wiegen, abhängig von der Wandstärke und 		Konstruktion. 

  

2. Flossen (Stabilisatoren) PLA: Diese sind relativ leicht. Flossen für eine Rakete 		dieser 	Größe könnten etwa 50-100 g wiegen. 

  

	 

3. Triebwerk 	Kombinierter Schubantrieb:Der Gewicht eines solchen Triebwerks 		kann variieren, aber typischerweise wiegt ein kleiner kombinierter 			Schubtriebwerk, der für diese Rakete geeignet ist, etwa 200-500 g. Dies ist 		schwerer als ein eines Feststofftriebwerk, da es zusätzliche Komponenten 		für die Steuerung und Landung enthält. 

  

4. Elektronik  Arduino und Sensoren: Die elektronische Steuerung inklusive 			Arduino, Servomotoren und Sensoren wird etwa 100-200 g wiegen. 

  

5. Stromversorgung 50-100 g, abhängig von der Kapazität und Art der Batterien. 

  

6. Weitere Komponenten Montagematerial, Befestigungen, etc.:  50-100 g. 

  

Geschätztes Gesamtgewicht	[Gramm] 

  

Rupf					200-500  

Flossen				50-100   

Triebwerk 				200-500  

Elektrotechnik			100-200  

Batterieen  				50-100  

Weitere Komponenten 		50-100  

  

Gesamt				650 - 1500   

  

Zusätzliche Überlegungen 

  

Sicherheit Die Sicherheit beim Betrieb eines Raketenmotors ist entscheidend. Alle 	Komponenten sicher befestigen und die Rakete strukturell stabilisieren. 

Landungssystem Das Rückkehrtriebwerk für die Landung wird das Gewicht		erhöhen, aber auch das Gewicht der Rakete zu reduzieren, da die Rakete 		eventuell einen Teil ihrer Startmasse während des Flugs verliert. [Nicht 		möglich] 

Die genaue Gewichtszusammensetzung hängt von den spezifischen Komponenten und deren Ausführungen ab. Es könnte hilfreich sein, eine detaillierte Berechnung und Simulation durchzuführen, um das endgültige Gewicht genauer zu bestimmen. 

 
Das Design eines kombinierten Schubtriebwerks für eine Rakete ist eine anspruchsvolle Aufgabe, da es mehrere Funktionen vereinen muss: Schub für den Aufstieg, Kontrolle für die Stabilität und gegebenenfalls eine Rückkehrfunktion für die Landung. Hier sind die grundlegenden Schritte und Überlegungen für den Bau eines solchen Triebwerks: 

1. Konzept und Design 

Zweck 

Start		Erzeugt genügend Schub, um die Rakete auf 1 km Höhe zu bringen. 

Stabilität	 Ermöglicht die Steuerung der Rakete während des Fluges. 

Landung	 Steuert die Landung ohne Fallschirm. 

Schlüsselfunktionen: 

Schubregelung  Der Hauptantrieb sollte leistungsstark genug sein, um die Rakete in die Luft zu bringen. 

Gimbaling: Eine Möglichkeit zur Steuerung der Richtung des Schubs (z.B. durch Verstellung des Schubvektors). 

Landetriebwerk: Ein kleinerer Motor oder eine Düse, um die Rakete beim Fall abzufangen. 

2. Komponenten 

Hauptantrieb: 

Typ: Ein Feststoffraketentriebwerk oder ein Flüssigkeitsraketentriebwerk könnte verwendet werden, wobei ein Flüssigkeitsantrieb in der Regel komplexer ist. 

Größe: Für eine Rakete dieser Größe könnte ein Schubbereich von 1-2 kN (Kilonewton) geeignet sein. 

Schubregelungssystem: 

Gimbaling Mechanismus: Dies ermöglicht das Neigen des Triebwerks, um die Flugrichtung zu ändern. Du könntest Servomotoren oder mechanische Steuerungen verwenden. 

Kraftstoffpumpe und Steuerung: Bei Flüssigkeitsantrieben sind eine Kraftstoffpumpe und Präzisionssteuerungen erforderlich. 

Landetriebwerk: 

Typ: Ein kleiner Rückkehrtriebwerk (z.B. ein kleiner Feststoffmotor) oder eine einstellbare Düse. 

Position: Integriere es so, dass es beim Landevorgang präzise gesteuert werden kann. 

3. Design und Bau 

Schubtriebwerk: 

Design: Berechne die Größe und das Schubprofil basierend auf dem Gewicht deiner Rakete und dem gewünschten Schub. 

Materialwahl: Verwende hitzebeständige Materialien für das Triebwerk, wie z.B. spezielle Legierungen oder Verbundstoffe. 

Herstellung: Baue oder kaufe ein Triebwerk, das den Anforderungen entspricht. Du kannst bestehende Modellraketentriebwerke modifizieren oder anpassen. 

Gimbaling-System: 

Mechanismus: Entwerfe einen Mechanismus, der das Triebwerk in verschiedene Richtungen neigen kann. 

Steuerung: Integriere Servomotoren oder einen elektrischen Antrieb für die Bewegung. 

Landetriebwerk: 

Design: Entwerfe ein separates Landetriebwerk oder eine Düse, die während des Abstiegs aktiviert wird. 

Integration: Stelle sicher, dass es sicher und zuverlässig während des Fluges und der Landung funktioniert. 

4. Steuerung und Integration 

Steuerungssystem: 

Arduino: Programmiere das Arduino-Board, um das Gimbaling-System und das Landetriebwerk zu steuern. Du benötigst Sensoren wie Gyroskope und Beschleunigungsmesser, um die Stabilität der Rakete zu überwachen. 

Software: Entwickle Software, die die Steuerung des Gimbals und die Aktivierung des Landetriebwerks basierend auf der aktuellen Fluglage und Höhe regelt. 

Tests und Anpassungen: 

Prototyping: Baue und teste den Prototyp deines Triebwerks und des Steuerungssystems. 

Feinabstimmung: Stelle sicher, dass alle Komponenten zuverlässig zusammenarbeiten und passe die Konstruktion nach den Testergebnissen an. 

5. Sicherheitsaspekte 

Sicherheit: Da es sich um ein komplexes System handelt, achte auf Sicherheitsvorkehrungen bei der Handhabung und dem Testen des Triebwerks. Berücksichtige Schutzmaßnahmen für dich selbst und andere. 

Das Bau eines kombinierten Schubtriebwerks ist eine anspruchsvolle Aufgabe und erfordert fundierte Kenntnisse in der Raketenwissenschaft und Technik. Es könnte hilfreich sein, sich mit Experten oder erfahrenen Raketenbauern auszutauschen und, falls möglich, professionelle Beratung oder Unterstützung in Anspruch zu nehmen. 

 
 

 

Entwurf 

 

 1. Berechnung des benötigten Schubs 

  

Notwendiger Schub 1,5 x der Masse. (Gewicht des zu befördernden Objekts + “Haftreibung” x 1,5 (Sicherheitskoifizient). 

   

2. Raketengrundgleichung (Tsiolkovsky-Gleichung) 

 

=\Delta v = v_e \cdot \ln \left( \frac{m_0}{m_f} \right) 

 

Delta v ist Bezug zwischen der Ausgangsgeschwindigkeit und die logarithmische Abhängigheit von der Masse beim Start bis um punk z=1000m. Der Treibstoff   [Ethanol / N2O (30% / 70%) wird durch je Düse, je Kammer linear abgegeben (Grund: Druckanpassung zwischen Ethanol 5-7 Bar und N2O 70-80 Bar)  

 

 

Um die Geschwindigkeit zu berechnen, die die Rakete benötigt, um die gewünschte Höhe von 1000 m zu erreichen, nutzen wir die Raketengrundgleichung. 

Raketengrundgleichung: 

  

  

Die Endmasse \( m_f \) ist die Masse der Rakete ohne Treibstoff, während \( m_0 \) die Startmasse der Rakete ist, die den Treibstoff enthält. 

  

### Umstellen der Gleichung nach \( \frac{m_0}{m_f} \): 

\[ 

\frac{m_0}{m_f} = e^{\frac{\Delta v}{v_e}} 

\] 

\[ 

m_0 = m_f \cdot e^{\frac{\Delta v}{v_e}} 

\] 

  

### Beispiel: 

Wenn die gewünschte Geschwindigkeitszunahme \( \Delta v = 400 \, \text{m/s} \) und die Ausströmgeschwindigkeit \( v_e = 2000 \, \text{m/s} \) beträgt, dann: 

\[ 

\frac{\Delta v}{v_e} = \frac{400}{2000} = 0{,}2 

\] 

\[ 

m_0 = m_f \cdot e^{0{,}2} = m_f \cdot 1{,}2214 

\] 

  

Das bedeutet, dass die Startmasse der Rakete \( m_0 \) etwa **22,14 %** größer sein muss als die Endmasse \( m_f \). 

  

--- 

  

## **3. Berechnung der Treibstoffmasse** 

  

Die Treibstoffmasse \( m_{fuel} \) ergibt sich aus der Differenz zwischen der Startmasse \( m_0 \) und der Endmasse \( m_f \): 

\[ 

m_{fuel} = m_0 - m_f 

\] 

Setze die berechneten Werte für \( m_0 \) ein: 

\[ 

m_{fuel} = m_f \cdot \left( e^{\frac{\Delta v}{v_e}} - 1 \right) 

\] 

Mit \( e^{\frac{\Delta v}{v_e}} = 1{,}2214 \): 

\[ 

m_{fuel} = m_f \cdot (1{,}2214 - 1) = m_f \cdot 0{,}2214 

\] 

  

### Zusammenfassung der Treibstoffmasse: 

Die Treibstoffmasse beträgt etwa \( 22{,}14 \% \) der Endmasse der Rakete \( m_f \). 

  

--- 

  

## **4. Treibstoffaufteilung (Ethanol und Lachgas)** 

  

Angenommen, der Treibstoff besteht aus Ethanol als Brennstoff und Lachgas als Oxidationsmittel, können wir die Masse von Brennstoff und Oxidationsmittel anhand ihrer Mischungsverhältnisse aufteilen. 

  

Angenommen, die Mischung besteht aus **30 % Brennstoff (Ethanol)** und **70 % Oxidationsmittel (Lachgas)**: 

\[ 

m_{\text{brennstoff}} = 0{,}3 \cdot m_{fuel} 

\] 

\[ 

m_{\text{oxidationsmittel}} = 0{,}7 \cdot m_{fuel} 

\] 

  

--- 

  

## **5. Arduino-Code für Ventilsteuerung und Schubvektorsteuerung** 

  

Nun wird der Arduino eingesetzt, um die Ventile für den Treibstoff und das Oxidationsmittel zu steuern sowie die Schubvektorsteuerung über Servos zu ermöglichen. 

  

### Arduino-Code: 

  

```cpp 

#include <Servo.h> 

  

// Servos für Gimbal (Schubvektorsteuerung) 

Servo servoPitch; 

Servo servoYaw; 

  

// Ventilsteuerung für Treibstoff und Oxidationsmittel 

int treibstoffVentil = 3;   // Pin für Ethanol-Ventil 

int oxidationsVentil = 4;   // Pin für Lachgas-Ventil 

  

void setup() { 

  // Servos initialisieren 

  servoPitch.attach(9);  // Servo für Pitch an Pin 9 

  servoYaw.attach(8);    // Servo für Yaw an Pin 8 

   

  // Ventil-Pins als Ausgang definieren 

  pinMode(treibstoffVentil, OUTPUT); 

  pinMode(oxidationsVentil, OUTPUT); 

   

  // Initiale Servo-Position (neutral) 

  servoPitch.write(90); 

  servoYaw.write(90); 

   

  // Ventile zu Beginn schließen 

  digitalWrite(treibstoffVentil, LOW); 

  digitalWrite(oxidationsVentil, LOW); 

} 

  

void loop() { 

  // Startbedingung (z.B. Countdown erreicht) 

  if (/* Bedingung für Start */) { 

    // Treibstoff- und Oxidationsmittel-Ventile öffnen 

    digitalWrite(treibstoffVentil, HIGH); 

    digitalWrite(oxidationsVentil, HIGH); 

  } else { 

    // Ventile schließen, wenn Bedingung nicht erfüllt 

    digitalWrite(treibstoffVentil, LOW); 

    digitalWrite(oxidationsVentil, LOW); 

  } 

  

  // Schubvektorsteuerung für Stabilität 

  int pitchPos = /* Berechnung der Pitch-Position */; 

  int yawPos = /* Berechnung der Yaw-Position */; 

   

  // Gimbal-Servos ansteuern 

  servoPitch.write(pitchPos); 

  servoYaw.write(yawPos); 

   

  delay(20);  // Kurze Wartezeit für Stabilität 

} 

``` 

  

### Funktionen des Codes: 

- **Ventilsteuerung**: Öffnet und schließt die Ventile für Ethanol und Lachgas, um den Schub zu starten und zu stoppen. 

- **Gimbal-Steuerung**: Bewegt die Servos, um den Schubvektor zu ändern und die Rakete zu stabilisieren. 

  

# 

 

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++ 

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++ 

 

 

. Grundlegende Komponenten 

Treibstofftank 

 (Ethanol 30%)	3-5 bar 

Material: Aluminium 7075 oder Titan 

Oxidator-Tank (N₂O 70%)	50-70 bar 

Material: Hochfestes Aluminium oder kohlefaserverstärkte Kunststoffe 

 
 

Brennkammer  
Inconel / Metal 316L 
Was ist Material 316L? 

Die Legierung 1.4404 oder 316L ist ein austenitischer rostfreier Stahl des Typs AISI 316, der aufgrund seines hohen Chrom- und Molybdängehalts in Verbindung mit einem niedrigen Kohlenstoffgehalt eine sehr gute Korrosionsbeständigkeit aufweist. 

 

 

 

  

 

?? Leitungslänge .. düse ??  
 

impulsparameter (Isp) 

??????????????????????????????????????????????????????????????????????????? 

Die maximale Verbrennungstemperatur von Ethanol (C₂H₅OH) und Distickstoffmonoxid (N₂O) hängt von den Mischungsverhältnissen, dem Druck und der Umgebung ab. Wenn wir von einer Mischung aus 30% Ethanol und 70% N₂O ausgehen, können wir eine theoretische Verbrennungstemperatur berechnen. 

  

1. **Reaktionsgleichung**: 

   Die theoretische Verbrennung von Ethanol mit N₂O kann durch die folgende Gleichung beschrieben werden: 

  

   \[ 

   C_2H_5OH + 3N_2O \rightarrow 2CO_2 + 3H_2O + 3N_2 

C2 H5 OH+3N2 O→2CO2 +3H2 O+3N2   

   \] 

  

2. **Berechnung der Adiabatenflammentemperatur**: 

   Um die maximale Flammentemperatur (adiabatische Flammentemperatur) zu berechnen, müssen die spezifischen Wärmen der Reaktionsprodukte sowie der Energiegehalt der Reaktanten berücksichtigt werden. Für Ethanol und N₂O beträgt die Verbrennungstemperatur unter Standardbedingungen (1 atm Druck) etwa **2980 K** bis **3100 K**. Diese Werte basieren auf idealen Annahmen ohne Wärmeverluste. 

  

3. **Einfluss des Mischungsverhältnisses**: 

   Bei einem Mischungsverhältnis von 30% Ethanol und 70% N₂O könnte die Temperatur aufgrund des niedrigeren Ethanolgehalts im Vergleich zu reinem Sauerstoff (wie z.B. in der Verbrennung mit reinem O₂) etwas niedriger ausfallen, jedoch immer noch im Bereich von **2500 K bis 2900 K**. 

  

### Einflussfaktoren: 

- **Druck**: Bei höheren Drücken kann die Verbrennungstemperatur steigen. 

- **Effizienz der Mischung**: Eine unvollständige Verbrennung würde die Temperatur reduzieren. 

  

Die exakte Temperatur hängt auch von den Bedingungen in der Brennkammer ab (z.B. Druck, Wärmeverluste). 

  

### Quellen: 

- Turns, S. R. *An Introduction to Combustion: Concepts and Applications*, 3rd edition, McGraw-Hill, 2012. 

- NASA CEA (Chemical Equilibrium with Applications) 
 
 
Der Begriff "Atmosphärendruck" (abgekürzt "atm") bezieht sich auf den Druck, der durch das Gewicht der Luft in der Erdatmosphäre in Meereshöhe erzeugt wird. Dieser Druck beträgt bei Normalbedingungen: 

  

- **1 atm** = 101,325 Pa (Pascal) = 1,01325 bar = 760 mmHg (Millimeter Quecksilbersäule). 

  

Der Atmosphärendruck variiert mit der Höhe. Bei Meereshöhe beträgt er etwa 1 atm, aber er nimmt mit zunehmender Höhe ab, weil die Luftdichte und damit das Gewicht der Luftsäule über einem Punkt abnehmen. 

  

Wenn in der Raketenanwendung von Verbrennungstemperaturen unter "Standardbedingungen" gesprochen wird, bezieht sich dies auf eine Umgebung bei 1 atm (Meereshöhe). In der Brennkammer einer Rakete können jedoch deutlich höhere Drücke herrschen, wodurch die Verbrennungstemperatur erhöht wird. 

 

 

 

 

 

Gemisch Triebwerk  
quellen  
 
 