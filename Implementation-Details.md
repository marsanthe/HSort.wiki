
### Variants And Duplicates
<p>
HSort differentiates between <strong> Duplicates </strong> and <strong> Variants </strong>.
</p>

#### Duplicates

<p>
EXAMPLE<br>
Take the following objects located somewhere in a folder called MyManga:
</p>


    A) [Taira Mune Suki Iinkai (Okunoha)] Anata no Machi no Shokushuyasan  Your Neighborhood Tentacle Shop.zip

    B) [Taira Mune Suki Iinkai (Okunoha)] Anata no Machi no Shokushuyasan  Your Neighborhood Tentacle Shop

    C) [Taira Mune Suki Iinkai (Okunoha)] Anata no   Machi no Shokushuyasan  Your Neighborhood Tentacle Shop

<p>
Let's assume A) was already added to the Library.<br>
When HSort encounters B) it is treated as a Duplicate of A), since both objects share the exact same name.<br>
HSort does not differentiate between folders, files or file-extensions.

When HSort encounters C) it is initially <strong>not</strong> a duplicate - note the extra space between "no" and "Machi"

But HSort <strong>normalizes</strong> object names before comparing them, which removes the additional space and turns C) into another duplicate of A.
</p>

#### Variants

<p>
EXAMPLE<br>
Take the following objects located somewhere in a folder called MyManga:
</p>

    A) [BUTA] Otonarisan My Neighbor [COMIC HOTMILK 2022-07] [English] [head empty] [Digital].zip

    B) [BUTA] Otonarisan My Neighbor [English] [head empty] [Decensored].zip


<p>
Object B) is <strong>not</strong> a duplicate of object A), since the object names are not identical.<br>
But since both share the exact same <strong>Title</strong>, object B) is considered a <strong>Variant</strong> of object A).<br>
</p>
<p>
The rationale behind this is, that objects with the same title but different meta-information can differ in such a way, that it is worth to add both to the library.
</p>