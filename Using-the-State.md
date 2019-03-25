<i>This page specifically refers to version [**e7f2bb9d4aff917141a26a9c6ef2573459213834**](https://github.com/lum-ai/odinson/tree/e7f2bb9d4aff917141a26a9c6ef2573459213834) of Odinson.  If you're using a newer version, it's possible (**likely**) usage details have changed.</i>

# Interacting with the Odinson state

This page provides walkthrough examples of how to store labeled spans in the Odinson state, and reference such spans in later queries.  

We'll examine how the state can be used both **programmatically** and **via the UI**.
 
## Programmatic usage

The [**linnaeus** taxonomy acquisition project](https://github.com/clulab/research/tree/master/linnaeus) is leverages Odinson to identify hypernymy relations using Hearst patterns.  

This project, written in Scala, first identifies [noun phrases (NPs)](https://github.com/clulab/research/blob/master/linnaeus/src/main/scala/org/clulab/linnaeus/apps/ExtractNPs.scala) before mining for [hypernymy relations that involve such NPs](https://github.com/clulab/research/blob/master/linnaeus/src/main/scala/org/clulab/linnaeus/apps/ExtractHypernyms.scala).

## Via the UI

This three-step example mines the [publicly available development index](https://public.lum.ai/data/odinson/pmc-sample/index.tar.gz) for mentions of certain diseases and their causes.

### Step 1: Explore/query
We'll start by attempting to find a subset of disease mentions using morphological clues (ex. <i>*oma</i> and <i>*itis</i>).

Enter the following pattern in the **Odinson Query** box:
```
[tag=/(NN|JJ).*/]* [tag=/N.*/ & lemma=/.*oma|itis/]
```

Run the following command in the terminal:
```
:query
```
[[/images/odinson-query-1-disease.png|disease-query-1-of-3]]

### Step 2: Committing results

Imagine we're satisfied with the results returned by our last query.  We can now commit those spans with a label of our choosing (ex. __Disease__).

We'll use the same pattern in the **Odinson Query** box:
```
[tag=/(NN|JJ).*/]* [tag=/N.*/ & lemma=/.*oma|itis/]
```

<i>NOTE: To support rapid query refinement, the UI will persist the most recently run query in the **Odinson Query** box.</i>

To save the results (i.e., matching spans) to the state using the label **Disease**, run the following command in the terminal:
```
:commit Disease
```
[[/images/odinson-query-2-disease.png|disease-query-2-of-3]]

### Step 3: Referencing committed results
Now that we've saved labeled results (i.e., <i>mentions</i>) to the state, we can now reference these mentions in subsequent patterns using the `@Label` syntax.

In the previous step, we stored mentions of certain diseases in our state using the **Disease** label.  Now let's mine the corpus for relations that capture possible causes of these diseases.  

Enter the following pattern in the **Odinson Query** box:
```
(?<patient> @Disease) <nsubjpass [lemma=cause] >nmod_by >nmod_such_as? >conj? (?<agent> [])
```
This pattern involves two **named captures** denoted by the `(?<argname> )` syntax.

To execute this query, run the following command in the terminal:
```
:query
```

[[/images/odinson-query-3-disease.png|disease-query-3-of-3]]