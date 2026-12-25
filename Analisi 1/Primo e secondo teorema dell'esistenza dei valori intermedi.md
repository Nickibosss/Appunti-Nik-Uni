## Primo
### Enunciato
Sia $f(x)$ una funzione coninua in un intervallo $[a,b]$. Allora $f$ assume tutti i valori compresi tra $f(a)$ e $f(b)$.

#### Dimostrazione
Supponiamo che $f(a)<f(b)$. Scegliamo un valore $y_{0}$ generico, in modo che $f(a)<y_{0}<f(b)$.
Creiamo $g(x)=f(x)-y_{0}$
Questo significa che:

$$
	\begin{gathered}
		g(a)=f(a)-y_{0}<0 \text{  perche` } y_{0}>f(a) \\
		g(b)=f(b)-y_{0}>0 \text{  perche` } y_{0}<f(b)
	\end{gathered}
$$

Ma per il teorema degli zeri esiste almeno un punto tale che $g(x_{0})=0$, che in questo caso significa che $f(x_{0})=y_{0}$.
Quindi $f$ assume tutti i valori in $[a,b]$.

## Secondo
### Enunciato
Sia $f(x)$ una funzione continua in un intervallo $[a,b]$. Allora $f(x)$, $\forall x \in[a,b]$ assume tutti i valori compresi tra il suo minimo $m$ e il suo massimo $M$.

#### Dimostrazione
Per il [[Teorema di Weierstrass (esistenza di massimi e minimi assoluti)]] sappiamo che esistono $x_{1}$ e $x_{2}$ tali che le proprie immagini sono esattmente $m$ e $M$.
Creiamo un intervallo $I=[m,M]$. Applichiamo il primo teorema a questo intervallo e siamo sicuri che l'immagine di $x : f(x) \in[m,M]$ é l'intervallo stesso.