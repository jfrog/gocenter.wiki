# Proposal: Scoring Go modules in GoCenter

## Introduction

Go developers often use several external websites in conjunction with [GoCenter](https://gocenter.io/) to determine the right Go module dependencies for their projects. The difficulty is in figuring out which metrics are important to modules and how well those metrics are taken care of in a specific Go module. So we turned to the Go community for feedback. If you have recently visited any of the JFrog booths at conferences, you might have participated in our [GoCenter](https://gocenter.io/) surveys. Based on the criteria that are deemed important by the community, [GoCenter](https://gocenter.io/) is introducing a module score yaml file that combines multiple metrics to determine the module score. This [yaml config](https://github.com/jfrog/gocenter/blob/master/moduleScore-v1.yaml) file is open to discussion and will be updated as both Go evolves and requirements on modules evolve. We invite the community to comment on the [proposal issue](https://github.com/jfrog/gocenter/issues/14) and/or make a pull request against [the scoring formula](https://github.com/jfrog/gocenter/blob/master/moduleScore-v1.yaml). We would love your feedback as we continue to improve the scoring system.

## Benefits to the Go community

Adding a score based on predetermined criteria will benefit developers in seeing how well a module is perceived and enables authors of modules to identify possible areas of improvement.

## Determining the score

The module scoring config file includes all the criteria, their type, and associated weight. The criteria and weight that makes up the score are configured in the [moduleScore-v1.yaml](https://github.com/jfrog/gocenter/blob/master/moduleScore-v1.yaml).

Here the code sample from the yaml file:
```
#Number of stars for the module in Github
stars:
    type: integer
    weight: 1/10
```

The first line is a _comment_ that explains the criterion. The second line is the _name_ of the criterion. The third line is the _type_ of criterion. The fourth line is the _weight_ of the criterion.

If the criterion is of type integer, the integer value is multiplied by the weight to get the points. If the criterion is of type boolean, the true(1) or false(0) boolean value is multiplied by the weight to get the points. The final module score is an aggregated value of all the criterion points.

For example:
```
#Number of stars for the module in Github
stars:
    type: 1280
    weight: 1/10
```

**Points calculated = 1280 \* 1/10 = 128**

```
#Is there a README available for Github project
readMeIsAvailable:
    type: true
    weight: 5
```
**Points calculated = 1 \* 5 = 5**

**Module score = 128 + 5 = 133**