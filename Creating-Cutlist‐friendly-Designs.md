As discussed in the [Introduction](https://github.com/aklinker1/onshape-cutlist/wiki/Introduction), because the cutlist is generated automatically from your project, you need to design it in a way that makes extracting the parts and calculating their sizes easy.

## THE ONE RULE

⚠️ **Parts must be oriented in a consistent manner** ⚠️

Specifically, each axis corresponds with the part's dimensions:

| Axis | Dimension |
| ---- | --------- |
| X    | Length
| Y    | Width
| Z    | Thickness

Here's an example Parts Studio with all the parts laid out and orientated with the correct axis:

<details>

<img width="1511" alt="Screenshot 2024-03-20 at 3 53 03 PM" src="https://github.com/aklinker1/onshape-cutlist/assets/10101283/ca1f7a79-e95a-4b60-9188-511aa2987876">

<img width="1512" alt="Screenshot 2024-03-20 at 4 03 53 PM" src="https://github.com/aklinker1/onshape-cutlist/assets/10101283/4f859596-dddd-4416-8271-6245d12dfc51">

</details>

You don't have to label the parts like I did in the above screenshots, but notice how they're all long parts laid flat horizontally. That's what you have to do.

### Glue-ups

If you plan on gluing up multiple boards into a thicker or wider board, don't design it as a single part. Instead, decide on board sizes used in the glue-up ahead of time, and use multiple parts, one for each peice of wood in the glue-up, just like you will in the real world.

<img width="926" alt="Screenshot 2024-04-07 at 9 25 04 PM" src="https://github.com/aklinker1/cutlist/assets/10101283/121f5c73-9916-467c-94b3-98c6dc125fba">

> https://cad.onshape.com/documents/6bfa3bb66e96f07082fc752f/w/931913c0da8360edfb9e1edf/e/c30ccc03eaf05bc8dad22ede

## Assemblies

Onshape Custlist Generator works using assemblies. That means to generate a cutlist, you have to assemble your design using your parts. You can use assemblies and sub-assemblies, rectangular patterns, all parts will be included in the cutlist.

The BOM you see on <https://cutlist.aklinker1.io> corresponds with the flat BOM available in Onshape.

## Materials

By default, parts do not have materials, and will show up as "Unknown" in <https://cutlist.aklinker1.io>. Materials are assigned in Onshape, and read when generating the cutlist.

To assign a material to a part, right click the part and select "Assign Material".