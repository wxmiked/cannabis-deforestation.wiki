Welcome to the cannabis-deforestation wiki!

# Data sources
## National Agriculture Imagery Program
* [Microsoft Planetary Computer NAIP archive](https://planetarycomputer.microsoft.com/dataset/naip) - A much easier way to access this data from 2010-present.
* [NAIP on Google Earth Engine](https://developers.google.com/earth-engine/datasets/catalog/USDA_NAIP_DOQQ)
  After setting up a Earth Engine project in GCP, you can use this example to browse imagery.
* [TorchGeo NAIP dataset](https://torchgeo.readthedocs.io/en/stable/api/datasets.html#naip)
* [USGS API Docs](https://m2m.cr.usgs.gov/api/docs/json/)
* [USGS API Test Page](https://m2m.cr.usgs.gov/api/test/json/) - Useful for debugging imagery requests.
* [USGS Data Distribution Service](https://dds.cr.usgs.gov/queue/pending/1) - Useful to debug USGS API requests.

### USGS EROS Data Products Request
On 2025-02-14, the following request was made to obtain access to the NAIP dataset from here: https://ers.cr.usgs.gov/profile/access
You first need to create a login.

* Data Products Required --> "NAIP over select California counties for the years between 2014 and 2018"
* Detailed Justification --> "Looking calculate the amount of deforestation in California counties between the years 2016 and 2018 for a public interest research project. The results will be published initially as a blog format and potentially in a peer-reviewed publication if successful."

## Calaveras County list of cannabis growers

### Public Records Act request
This 2016 [Calaveras Enterprise article](https://www.calaverasenterprise.com/articles/news/planning-department-releases-list-of-pot-growers/) mentions that:
  1. "A list of nearly 1,000 applicants to be legal cannabis growers in Calaveras County was released Wednesday by the Calaveras County Planning Department."
  1. '“This is a snapshot in time as of last Friday,” said Planning Director Peter Maurer on Thursday. “We’re going to update this list every week.'
  1. On 2025-01-23, a Public Records Act request was sent to the Calaveras County Planning Comission requesting:
  ```
Dear Planning Commission Clerk,

I am submitting Public Records Act to your department. Respectfully, you have 10-calendar days to comply with this request under California law.

The Calaveras Enterprise published an article in 2016 with a copy of a "list of nearly 1,000 applicants [cannabis grower]", which was released by your department. https://www.calaverasenterprise.com/articles/news/planning-department-releases-list-of-pot-growers/

That same article references weekly updates to that list. Specifically, '“This is a snapshot in time as of last Friday,” said Planning Director Peter Maurer on Thursday. “We’re going to update this list every week.'

Can you please send me the last, most up-to-date version of that spreadsheet? I request the list in an original digital format, not photocopied, such as PDF or XLS. I am willing to accept a digital copy to my email address to save reproduction costs.

Please let me know if you need any additional information.

Thank you,
Mike Dvorak
  ```

### PRA response
Only four short days later, I got the following response from the Calaveras County Planning Commission Department:
```
Good Morning,

Per your request, please find attached the last list of registrants from the Urgency Ordinance that was published in February 2018. Unfortunately the only format that we appear to have it in is a pdf.

Please feel free to contact me if you have any questions.

Regards,
Ben Diamond
```

[public record cannabis cultivation database feb 2018.pdf](https://github.com/user-attachments/files/18575077/public.record.cannabis.cultivation.database.feb.2018.pdf)

# Machine learning tools
* [FastAI-TorchGeo extension](https://github.com/butchland/fastai-torchgeo)
* [FastAI TorchGeo tutorial using LandSat for feature classification](https://github.com/butchland/fastai-torchgeo/blob/master/nbs/tutorials/03-eurosat-classification.ipynb)