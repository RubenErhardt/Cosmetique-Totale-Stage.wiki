## Intro
**Sinds kort is GSAP geïmplementeerd in Webflow en daar ga ik nu mee testen. Hiermee kan ik krachtige animaties bouwen die verder gaan dan de standaard Webflow-interacties – denk aan soepelere overgangen, scroll-animaties en meer creatieve controle. Ik ga nu experimenteren met de mogelijkheden om onze interfaces nog dynamischer en aantrekkelijker te maken.**

### voorbeeld
![image](https://github.com/user-attachments/assets/dea0c3b8-b580-4c7d-9c85-f9d35f02b5c8)
https://www.youtube.com/watch?time_continue=18&v=680CbfHfQxo&embeds_referring_euri=https%3A%2F%2Fgsap.com%2F&source_ve_path=MTM5MTE3LDI4NjY2

```JS
<script>
  addEventListener("DOMContentLoaded", (e) => {
    gsap.to(".logo-images", {
      rotation: 360,
      duration: 3,
      ease: "linear",
      repeat: -1
    });
  });
</script>
```
![image](https://github.com/user-attachments/assets/08668e8a-1d98-4832-99e9-00188fed0793)
