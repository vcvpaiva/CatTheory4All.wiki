\begin{definition}[category]
A category {\rm C} consists of a collection of objects ($A$, $B$,...)
and a collection of morphisms, or maps, ($f$, $g$, ...) between these objects,
written  as Hom$_{\rm C}(A,B)$ or $f\colon A\to B$, 
 satisfying some conditions. 

Each morphism has a domain object and a codomain object.
If the  $dom(f)=A$ and $cod(f)=B$, we write
the morphism as $f\colon A\to B$.

\begin{enumerate}
\item Given morphisms $f\colon A\to B$ and $g\colon B\to C$,
such that the codomain of $f$ is equal to domain of $g$,
there is an operation of composition which produces a composite map.
The composite map $f;g$ has domain $A$ and codomain $C$;

\item Composition of morphisms is associative: $(f;g);h= f;(g;h)$. Diagramatically:
\[\commdiag{
A &\rTo{f}{} & B & &\cr
 & \rdTo_{f;g} &\dTo{}{g} & \rdTo^{g;h}\cr
 &\SE{f}{} &C &\rTo_h &D}\]

\item Each object $A$ has an identity morphism
$id_A\colon A\to A$ such that, if $f\colon A\to B$, then $id_A;f=f=f;id_B$.
\end{enumerate}

\[\commdiag{
A &\rTo{id_A}{} & A \cr
 & \rdTo_f &\dTo{}{f} \cr
 &\SE{f}{} &B}
 \hspace{.3in}
 \commdiag{
A &\rdTo{}{} &  \cr
\dTo{f}{} &\rdTo^f  & \cr
B &\rTo{}{id_B} &B}\]

\end{definition}
