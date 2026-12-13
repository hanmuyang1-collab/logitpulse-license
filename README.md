# LogitPulse License 1.1

This is an open model license created by Han Muyang. Anyone can use it for their own models. The canonical text is in [LICENSE.md](LICENSE.md), and an identical copy is on Hugging Face: [Logitpulse/logitpulse-license](https://huggingface.co/Logitpulse/logitpulse-license).

It succeeds the Velandris License 1.0. The 1.0 text is kept unchanged in [VELANDRIS-LICENSE-1.0.md](VELANDRIS-LICENSE-1.0.md) for works that were released under it.

- **What users may do:** use, modify, merge, fine-tune and redistribute the model, commercial use included, outside the Restricted Territories.
- **Restricted Territories (Section 3):** no use, deployment, distribution or hosted access in, or for people and companies based in:
  - the United States (including its territories);
  - Central America (Belize, Costa Rica, El Salvador, Guatemala, Honduras, Nicaragua, Panama);
  - South America;
  - Russia.
- **What users must do:**
  - keep the license and NOTICE file;
  - give attribution;
  - disclose any modifications;
  - not pass off a Derivative under the original model's name;
  - pass the territorial restriction on to everyone they distribute to, and geo-restrict any hosted service.
- **Use restrictions:** illegal use; weapons and malware; harassment and surveillance; fraud and disinformation; harm to minors; unreviewed automated decisions about people.
- **Honesty clause:** no one may market a model as "honest" or "factual" after deliberately removing its honesty behaviour.

## Use it on your model
1. Copy `LICENSE.md` into your repo as `LICENSE`, unchanged.
2. Add a `NOTICE` file:
   ```
   <Model name> is licensed under the LogitPulse License 1.1.
   Licensor: <your name>
   Attribution: "Built on <Model name> by <your name>"
   Governing law: <your jurisdiction>          (optional; default Hong Kong SAR)
   Third-party components: <name, license>     (if any)
   ```
3. On Hugging Face, put this in your model card's YAML header:
   ```yaml
   license: other
   license_name: logitpulse
   license_link: https://huggingface.co/Logitpulse/logitpulse-license/blob/main/LICENSE.md
   ```

The territorial restriction does not apply to third-party components that come under their own licenses (for example Apache-2.0 base models).

This license is not legal advice. Have it reviewed before you rely on it commercially.
