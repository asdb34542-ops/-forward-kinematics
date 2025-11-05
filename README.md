# -forward-kinematics
أفتراض الزوايا 
\theta_1=30^\circ,\ \theta_2=45^\circ,\ \theta_3=-20^\circ.
طول الوصلات: L_1=15\ \text{cm},\ L_2=10\ \text{cm},\ L_3=4\ \text{cm}.

نحسب: \phi=\theta_1+\theta_2+\theta_3=30+45-20=55^\circ.

نستخدم المعادلات:
\begin{aligned}
x &= L_1\cos\theta_1 + L_2\cos(\theta_1+\theta_2) + L_3\cos\phi\\[4pt]
y &= L_1\sin\theta_1 + L_2\sin(\theta_1+\theta_2) + L_3\sin\phi
\end{aligned}

قيم الجيب وجيب التمام المستخدمة:
\begin{aligned}
\cos30^\circ&=0.8660254038,\quad &\sin30^\circ&=0.5\\
\cos75^\circ&=0.2588190451,\quad &\sin75^\circ&=0.9659258260\\
\cos55^\circ&=0.5735764364,\quad &\sin55^\circ&=0.8191520443
\end{aligned}

حساب x خطوة-بـ-خطوة:
\begin{aligned}
15\cos30^\circ &= 15\times0.8660254038 = 12.990381057\\
10\cos75^\circ &= 10\times0.2588190451 = 2.588190451\\
4\cos55^\circ  &= 4\times0.5735764364 = 2.2943057456\\
x &= 12.990381057 + 2.588190451 + 2.2943057456 = 17.8728772532\ \text{cm}
\end{aligned}

حساب y:
\begin{aligned}
15\sin30^\circ &= 15\times0.5 = 7.5\\
10\sin75^\circ &= 10\times0.9659258260 = 9.65925826\\
4\sin55^\circ  &= 4\times0.8191520443 = 3.2766081772\\
y &= 7.5 + 9.65925826 + 3.2766081772 = 20.4358664372\ \text{cm}
\end{aligned}

النتيجة بتقريب:
\boxed{x \approx 17.873\ \text{cm},\qquad y \approx 20.436\ \text{cm},\qquad \phi \approx 55^\circ}
