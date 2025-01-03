<h3> Real case study </h3>
 This study aims to identify breast cancer causes and predict the therapeutic targets using the GUI <code> boonify </code>.
<code>breast-cancer.boon</code> contains the Boolean network used for breast cancer study.
The analysis is decomposed into two phases: first, we will consider the prediction of mutations causing breast cancer, 
and then the prediction of therapeutic actions to cure <b>BRCA1</b> cancer.


In this section, we will detail the operations to apply with <code>boonify.py</code> to achieve these predictions. 
Following and testing this scenario will contribute to a deeper understanding of the potentiality of BooN for regulatory network analysis and its philosophy.

<code>breast-cancer-study.py</code> is a Jupyter program defining all the steps of this analysis based on the methods of the module <code>boon.py</code> without using the GUI. 

<h4> Start the analysis </h4>
<ul>
<li> <b> first open <code>breast-cancer.boon</code> file </b>. The model depicts a regulatory network in normal cell conditions.

<!-- ![open-file](https://github.com/user-attachments/assets/aba4a7ff-45ac-43bf-a473-1df0ba2687bc) -->
<p align="center">
<img src="https://github.com/user-attachments/assets/aba4a7ff-45ac-43bf-a473-1df0ba2687bc" alt="Open BC Boolean Network" width="500" height="502">
</p>
</li>

<li> <b> Compute the stable stables. </b>  Two possible stable states are shown which respectively correspond to the apoptosis and the cellular division initiation.
Please remember that each stable state is presumably associated to a characteristic phenotype.
<!--  ![stable-states](https://github.com/user-attachments/assets/a77bf07a-46c1-4df4-8a4d-a780d39f86cd) -->
<!-- ![stable-states](https://github.com/user-attachments/assets/66fb2625-8cfe-4e7b-bf51-7287fd721938) -->

<table width=97% border=1 cellpadding=5 cellspacing=50 align="center"> 
<tr>
<td>
<img src="https://github.com/user-attachments/assets/a77bf07a-46c1-4df4-8a4d-a780d39f86cd" alt="Stable states" width="500" height="507">
</td>
<td>
<img src="https://github.com/user-attachments/assets/66fb2625-8cfe-4e7b-bf51-7287fd721938" alt="Stable states" width="155" height="507">
</td>
</tr>
</table> 

<p align="center">
<img src="https://github.com/user-attachments/assets/a77bf07a-46c1-4df4-8a4d-a780d39f86cd" alt="Stable states" width="500" height="507">
</p>
</li>
</ul>

<h4> Predicting mutations causing breast cancer</h4>
<ul>
<li> A cancerous situation corresponds here to a particular hallmark of cancer: the loss of apoptosis, enabling cell immortality. 
Cell division thus becomes the only phenotype describing the development of metastases.</li>
<li> The biomarkers are CyC1 and Bax. The following profile of both biomarkers at a stable state corresponds to apoptosis:  <code>CycD1=False, Bax=True</code>.
By contrast, when <code>CycD1=True, Bax=False</code> the stable state represents the cell division.
These two bio-marking exist at stable states in the initial normal cell condition.</li>

<li>The onset of cancer is thus linked to the loss of apoptosis,
which is indicated by the absence of its respective marking at a stable state.
<li> To induce the cancerous conditions, open the <b>Controllability</b> window and set Cyc1 to False and Bax to True in the <b>Destiny</b> sheet. </li>
<li> Then, select <b>[Avoid]</b> and <b>[Necessity]</b>. The programmed query is thus: 
<i>"No stable state has the following profile for the biomarkers:  <code>Cyc1=False, Bax=True</code>."</i>
  "</li>

<li> Execute this query. 3469 Models are produced and 9 solutions are found. 
Note that a large number of models may require significant computational time.</li>
<li> The solutions describe the mutations required to trigger breast cancer. The validity of these predictions 
can be verified in the literature for single mutations. </li>
</ul>

<!--  ![controllability](https://github.com/user-attachments/assets/714633b3-f8ca-4516-af72-c38625d5a462) -->
<p align="center">
<img src="https://github.com/user-attachments/assets/714633b3-f8ca-4516-af72-c38625d5a462" alt="Controllability" width="500" height="507">
</p>

<h4>Predicting therapeutic actions</h4>
<ul>
<li> Among the solutions describing the mutations causing cancer, we do focus on BRCA1 mutation. 
Hence, we select BRCA1=False (Solution 4) and apply it. Normally, the <b>Controllability</b> window closes.  </li>
<li> You can check that the modification is applied by opening the <b>BooN View</b> window, and you can also verify that the stable states have changed.
 We now have <code>Cyc1=True,Bax=False</code> at stable state.</li>
<li> Now, we examine the conditions for curing BRCA1-cancer. Open the <b>Controllability</b> window again. </li>
<li> The therapeutic actions thus must recover the apoptosis.</li>
<li> Again, fix Cyc1 to False and Bax to True. </li>
<li> Moreover, open the <b>observer</b> sheet and also check BRCA1 for excluding it to the potential targets since the mutation definitively freezes its state. </li>
<li> Select <b>[Reach]</b> and <b>[Possibility]</b>. The programmed query is thus: <i>'There exists a stable state having <code>Cyc1=False, Bax=True</code>'</i>.
</li>
<li> Execute this query. Notice that the Possibility is always faster than the necessity. Three solutions are available. Please check their validity in literature.</li>
<li> Note that among the solutions, the controllability discovers that inhibiting PARP1 is a potential therapeutic target. Actually, PARP1 is the lethal partner of BRCA1 
enabling targeted cancerous therapy, and the lethal partners are hard to discover. </li>
</ul>
<!-- ![drugtarget](https://github.com/user-attachments/assets/efed99b8-464c-4901-92a7-2572af67a153) -->

<p align="center">
<img src="https://github.com/user-attachments/assets/efed99b8-464c-4901-92a7-2572af67a153" alt="Drug Target Inference" width="500" height="507">
</p>