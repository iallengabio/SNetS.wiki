# In this tutorial, we are going to describe the files of settings
## Exist 4 (four) files: network, physicalLayer, simulation and traffic
### Sintax of file network
{
"guardBand":value,
"bvtSpectralAmplitude":value,
"modulations":[{"name":"value","M":value,"maxRange":value,"SNR":value}],
"nodes": [{"name":"value","transmitters":value,"receivers":value,"regenerators":value}],
"links": [{"source":"value","destination":"value","size":value,"slots":value,"spectrum":value}]
}
### Sintax of file pyshicalLayer
{
"activeQoT":boolean,
"activeQoTForOther":boolean,
"activeASE":boolean,
"activeNLI":boolean,
"typeOfTestQoT":value,
"rateOfFEC":value,
"guardBand":value,
"power":value,
"spanLength":value,
"fiberLoss":value,
"fiberNonlinearity":value,
"fiberDispersion":value,
"dispersionCompensationRatio":value,
"constantOfPlanck":value,
"centerFrequency":value,
"noiseFigureOfOpticalAmplifier":value,
"powerSaturationOfOpticalAmplifier":value,
"noiseFactorModelParameterA1":value,
"noiseFactorModelParameterA2":value,
"opticalNoiseBandwidth":value
}
### Sintax of file simulation
{
"networkType":value,
"rmlsaType":value,
"requests":value,
"loadPoints":value,
"replications":value,
"grooming":"string",
"routing":"string",
"spectrumAssignment":"string",
"integratedRmlsa":"string",
"modulationSelection":"string",
"regeneratorAssignment":string,
"activeMetrics":
	{"BlockingProbability":boolean,
	 "BandwidthBlockingProbability":boolean,
	 "SpectrumUtilization":boolean,
	 "SpectrumSizeStatistics":boolean,
	 "ExternalFragmentation":boolean,
	 "RelativeFragmentation":boolean,
	 "TransmittersReceiversRegeneratorsUtilization":boolean,
	 "EnergyConsumption":boolean,
	 "ModulationUtilization":boolean,
	 "ConsumedEnergy":boolean}
}
### Sintax of file traffic
{
"requestGenerators":
[{"source":"value","destination":"value","arrivalRate":value,"arrivalRateIncrease":value,"holdRate":value,"bandwidth":value}]
}