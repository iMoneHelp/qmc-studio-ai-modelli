# QMC Studio AI — archivio dei modelli (versione 1.80.2)

Solo pesi di modelli e librerie del motore di QMC Studio AI, scaricati dall'app QMC Tracker sul telefono, dove il
motore lavora senza rete. **Nessun dato personale, nessuna foto, nessun template.** Le immagini delle persone non
passano mai di qui: l'archivio si legge soltanto.

I file sono parti da ≤ 16 MB (compresse con gzip dove indicato nel manifest dell'app), con impronta SHA-256 nel
nome e nel manifest: il telefono verifica ogni parte prima di salvarla.

| Modello | Origine e licenza | Peso | Parti |
|---|---|---|---|
| ghost | GHOST 2 (ai-forever) — Apache-2.0 | 91.4 MB | 6 |
| aura | AuraFace (fal) — Apache-2.0 | 58.0 MB | 4 |
| trad | traduttore QMC (nostro) | 1.0 MB | 1 |
| ortwasm | onnxruntime-web 1.31.1 — MIT | 3.8 MB | 1 |
| mptask | MediaPipe Face Landmarker — Apache-2.0 | 3.8 MB | 1 |
| live_portrait_feature_extractor | LivePortrait — MIT | 3.1 MB | 1 |
| live_portrait_motion_extractor | LivePortrait — MIT | 104.6 MB | 7 |
| live_portrait_generator | LivePortrait — MIT | 189.5 MB | 12 |
| bisenet_resnet_34 | BiSeNet face parsing — MIT | 87.1 MB | 6 |
| yunet | YuNet (OpenCV Zoo) — MIT | 0.2 MB | 1 |
| gfpgan | GFPGAN 1.4 (TencentARC) — Apache-2.0 | 156.9 MB | 10 |
| migan | MI-GAN (Picsart) — MIT | 24.5 MB | 2 |
| trad_R1 | traduttore QMC R1 (nostro, addestrato su volti inventati) | 7.9 MB | 1 |
| trad_K3 | traduttore QMC K3 (nostro, addestrato su volti inventati) | 5.5 MB | 1 |

I modelli di terze parti sono ridistribuiti nei termini delle loro licenze (MIT o Apache-2.0, testi presso i progetti
originali); alcuni sono convertiti in ONNX o ridotti a 8/16 bit. Nota: GFPGAN e BiSeNet sono stati addestrati da
terzi su raccolte di volti con licenza non commerciale (FFHQ, CelebAMask-HQ): il codice e i pesi sono MIT/Apache,
il rischio residuo sui dati di addestramento è annotato nella documentazione del progetto.

## Prova del ridisegno (opzione B, 24/12/2026 — solo misura, non ancora usato dall'app)

| File | Origine e licenza | Peso | Parti |
|---|---|---|---|
| `ridisegno/unet_q8_0…3.pNN` | UNet di DreamShaper 8 (Lykon, CreativeML OpenRAIL-M) con LCM-LoRA SD 1.5 (latent-consistency, openrail++) fusa, int8, divisa in 4 pezzi da eseguire uno dopo l'altro (memoria dell'iPhone) | 822 MB | parti da 48 MB |

Le licenze OpenRAIL permettono l'uso anche commerciale con le restrizioni d'uso della licenza (che si trasmettono a chi
ridistribuisce i pesi): testo in https://huggingface.co/spaces/CompVis/stable-diffusion-license.
