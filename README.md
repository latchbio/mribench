# MRIBench

**Benchmarking AI agents on MRI image analysis**

Tests whether AI agents can analyze real magnetic resonance imaging (MRI) examinations of patients: finding and outlining lesions in the brain, spine, abdomen, pelvis, limbs and heart, grading and measuring what they find, and reaching the conclusion a trained radiologist would. Each task pairs real image data with a specific clinical question, and the agent returns a structured answer that is graded deterministically. Scores show the share of attempts that reach the correct answer, counting refusals and errors as failures. A higher score means the model is more accurate at these tasks.

In this repo, there are 5 public example tasks that use the same structure and content as benchmark questions.

## License

Apache 2.0 - see [LICENSE](LICENSE).
