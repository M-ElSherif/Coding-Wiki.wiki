

# 1. **Unit Testing - NUnit**

## Alternative way to provide test data that changes based on environment

- Ideally use [[TestCaseSource]](https://docs.nunit.org/articles/nunit/writing-tests/attributes/testcasesource.html) attribute to write unit tests, however if the test data is variant in nature (environment specific for example), below is an alternative approach

```C#
using System.Collections.Generic;
using NUnit.Framework;
using PlaceHolder.Integration.Client.Extensions.eClinicalWorks.Services;
using PlaceHolder.Integration.Client.Extensions.eClinicalWorks.Services.Entities.Patient;
using PlaceHolder.Integration.Client.Extensions.eClinicalWorks.Services.Entities.PatientSearch;

namespace PlaceHolder.Integration.Client.Extensions.eClinicalWorks.Tests.Integration.Endpoints
{
    [TestFixture]
    [Category("ExternalServiceDepend")]
    public class SmartSearchIntegrationTests : IntegrationTestsBase
    {
        private IplaceCloudService _placeCloudService;
        private static string _basePatientId;
        private static PatientResult _basePatientResult;
        private Dictionary<SmartSearchQuery, string> _testQueries;

        [OneTimeSetUp]
        public void OneTimeSetup()
        {
            _placeCloudService = GetplaceCloudService();
            _basePatientId = GetOrCreatePatientId(option: TestContextOption.Class);
            _basePatientResult = _placeCloudService.GetPatient(_basePatientId);

            _testQueries = new Dictionary<SmartSearchQuery, string>()
            {
                { SmartSearchQuery.ChartNumber, _basePatientResult.Patient.Id },
                { SmartSearchQuery.LastName, _basePatientResult.Patient.LastName },
                { SmartSearchQuery.LastNameFirstName, _basePatientResult.Patient.LastName + "," + _basePatientResult.Patient.FirstName },
                { SmartSearchQuery.DateOfBirth, _basePatientResult.Patient.DateOfBirth.Raw }
            };
        }

        [TestCase(SmartSearchQuery.ChartNumber, TestName = "Search query: chart number only")]
        [TestCase(SmartSearchQuery.LastName, TestName = "Search query: last name only")]
        [TestCase(SmartSearchQuery.LastNameFirstName, TestName = "Search query: last name, first name")]
        [TestCase(SmartSearchQuery.DateOfBirth, TestName = "Search query: date of birth only")]
        public void SmartSearch_Imports_Patient(SmartSearchQuery queryKey)
        {
            if (!_testQueries.TryGetValue(queryKey, out var queryValue))
            {
                return;
            }

            SmartSearchResult smartSearchResult = _placeCloudService.SmartSearch(queryValue);
            SmartSearchPatient smartSearchPatient = smartSearchResult?.Patients?.Find(p => p.Id == _basePatientId);

            Assert.AreEqual(_basePatientResult.Patient.Id, smartSearchPatient.Id);
            Assert.AreEqual(_basePatientResult.Patient.LastName, smartSearchPatient.LastName);
            Assert.AreEqual(_basePatientResult.Patient.FirstName, smartSearchPatient.FirstName);
            Assert.AreEqual(_basePatientResult.Patient.DateOfBirth.Raw, smartSearchPatient.DateOfBirth.Raw);
        }
    }

    public enum SmartSearchQuery
    {
        ChartNumber,
        LastName,
        LastNameFirstName,
        DateOfBirth
    }

}

```

# 2. **Serialize and Deserialize**

## **JToken Deserialization**

[Serialization Error Handling](https://www.newtonsoft.com/json/help/html/SerializationErrorHandling.htm)

This is an example of converting a JObject into an Object, while handling exception that can occur during deserialization. If an exception occurs during serialization, we throw the exception upstream instead of allowing the exception to fail at runtime.

```C#
    protected static T DeserializeJObject<T>(JObject jObject)
    {
        if (jObject == null)
        {
            throw new ArgumentNullException($"No JSON object was provided: {nameof(jObject)}");
        }

        T alert = jObject.ToObject<T>(JsonSerializer.Create(new JsonSerializerSettings()
        {
            Error = delegate (object sender, ErrorEventArgs args)
            {
                Exception exception = args.ErrorContext.Error;
                if (!(exception is FormatException))
                {
                    throw exception;
                }
                args.ErrorContext.Handled = true;
            }
        }));

        return alert;
    }
```

## **JSON to Text File and Text File to JSON**

- In an effort to be able to generate a "configuration" file for an application ie. a file that holds settings, and read a configuration file into a configuration object I implemented the following
- Used this for a desktop application where the end user can select to read in config files or create a config file

```C#
    public class JsonConfigFileManager
    {
        public static void GenerateJsonFile(AppointmentGeneratorConfiguration config, FileStream fileStream)
        {
            if (config == null) throw new ArgumentNullException(nameof(config));
            if (fileStream == null) throw new ArgumentNullException(nameof(fileStream));

            var serializer = new JsonSerializer();
            using (StreamWriter sw = new StreamWriter(fileStream))
            using (JsonWriter writer = new JsonTextWriter(sw))
            {
                writer.Formatting = Formatting.Indented;
                serializer.Serialize(writer, config);
            }
        }

        public static AppointmentGeneratorConfiguration? ReadJsonFile(FileStream fileStream)
        {
            if (fileStream == null) throw new ArgumentNullException(nameof(fileStream));

            var serializer = new JsonSerializer();
            AppointmentGeneratorConfiguration? config = null;
            using (StreamReader sr = new StreamReader(fileStream))
            {
                config =
                    (AppointmentGeneratorConfiguration?)serializer.Deserialize(sr,
                        typeof(AppointmentGeneratorConfiguration));
            }

            return config;
        }
    }

    // Example usage
    FileStream fs = new FileStream(_testConfigFilePath, FileMode.Create);

    JsonConfigFileManager.GenerateJsonFile(_testConfig, fs);
```

## **Deserializing enum property to string**

Use the `StringEnumConverter` class [StringEnumConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Converters_StringEnumConverter.htm)

Can use as an attribute

```C#
using Newtonsoft.Json;
using Newtonsoft.Json.Converters;

[JsonConverter(typeof(StringEnumConverter))]
public Gender Gender { get; set; }
```

Or assign to serializer

```C#
serializer.Converters.Add(new Newtonsoft.Json.Converters.StringEnumConverter());
```


## **JSON to CSV**

[Source](https://stackoverflow.com/a/58035299)

The JSON file containing an array is dynamic and may have any number of fields

```csharp
    public static string JsonToCsv(string jsonContent, string delimiter)
    {
        var expandos = JsonConvert.DeserializeObject<ExpandoObject[]>(jsonContent);

        using (var writer = new StringWriter())
        {
            using (var csv = new CsvWriter(writer))
            {
                csv.Configuration.Delimiter = delimiter;

                csv.WriteRecords(expandos as IEnumerable<dynamic>);
            }

            return writer.ToString();
        }
    }
```

## **TestDataManager to dynamically deal with json test data**

```csharp
    internal class TestDataManager
    {
        public IList<string> ApprovedSiteServiceKeys => _approvedSiteServiceKeys;

        private Dictionary<string, dynamic> _testData;

        private Dictionary<string, dynamic> _sharedTestData;

        private Dictionary<string, dynamic> _globalTestData;

        private List<string> _approvedSiteServiceKeys;

        private const string TestEnvironmentParam = "TestEnvironment";

        private readonly string _testEnvironment = TestContext.Parameters.Get(TestEnvironmentParam,
            ConfigurationManager.AppSettings["DefaultTestEnvironment"]);

        private readonly string _testDataPath = ConfigurationManager.AppSettings["IntegrationTestDataPath"];

        private readonly string _solutionTestDataPath = ConfigurationManager.AppSettings["SolutionIntegrationTestDataPath"];

        private string TestDataDirectory =>
            Path.Combine(TestContext.CurrentContext.TestDirectory, _testDataPath);

        private string EnvironmentDirectory =>
            Path.Combine(TestContext.CurrentContext.TestDirectory, _testDataPath, _testEnvironment);

        private string SolutionEnvironmentDirectory =>
            Path.Combine(TestContext.CurrentContext.TestDirectory, _solutionTestDataPath, _testEnvironment);

        private string SharedEnvironmentDirectory =>
            Path.Combine(TestContext.CurrentContext.TestDirectory, _testDataPath, "Shared");

        private string SolutionSharedEnvironmentDirectory =>
            Path.Combine(TestContext.CurrentContext.TestDirectory, _solutionTestDataPath, "Shared");

        private readonly NewtonsoftSerializer _serializer = new NewtonsoftSerializer();

        public TestDataManager()
        {
            LoadTestData();
        }

        public T GetTestData<T>(string key, IDictionary<string, string> macros = null)
        {
            if (key == null)
            {
                throw new ArgumentNullException(nameof(key));
            }

            var settings = new JsonSerializerSettings { DateParseHandling = DateParseHandling.None };

            string testCaseName = TestContext.CurrentContext.Test.MethodName;

            try
            {
                // Check Environment/TestClassName.json
                if (_testData != null && !string.IsNullOrWhiteSpace(testCaseName) && _testData.ContainsKey(testCaseName))
                {
                    string testCaseText = ReplaceMacros(_testData?[testCaseName].ToString(), macros);

                    dynamic testCaseData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(testCaseText, settings);

                    return JsonConvert.DeserializeObject<T>(testCaseData[key].ToString(), settings);
                }
            }
            catch (KeyNotFoundException)
            {
                Console.WriteLine($"Key: {key} not found in test specific data. Checking environment globals...");
            }

            // Check Environment/Globals.json
            if (_globalTestData != null && _globalTestData.ContainsKey(key))
            {
                string testDataText = ReplaceMacros(_globalTestData[key].ToString(), macros);
                return JsonConvert.DeserializeObject<T>(testDataText, settings);
            }

            if (string.IsNullOrWhiteSpace(testCaseName))
            {
                throw new InvalidOperationException("Test case cannot be null or empty.");
            }

            // Check Shared/TestClassName.json
            if (_sharedTestData != null && _sharedTestData.ContainsKey(testCaseName))
            {
                string testCaseText = ReplaceMacros(_sharedTestData?[testCaseName].ToString(), macros);

                dynamic testCaseData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(testCaseText, settings);

                return JsonConvert.DeserializeObject<T>(testCaseData[key].ToString(), settings);
            }

            throw new InvalidOperationException("Test data was not found");
        }

        public void ValidateResponse<T>(Func<T> requestFunc, string testDataKey, IDictionary<string, string> macros = null,
            Action<string, string> validation = null)
        {
            T response = requestFunc();
            string responseText = ToJson(response);

            T expectedResponse = GetTestData<T>(testDataKey, macros);
            string expectedResponseText = ToJson(expectedResponse);

            if (validation is null)
            {
                Assert.AreEqual(expectedResponseText, responseText);
                return;
            }

            validation(expectedResponseText, responseText);
        }

        public string ToJson<T>(T data)
        {
            return _serializer.SerializeObject(data);
        }

        #region Developer use only

        public void UpdateResponse<T>(Func<T> requestFunc, string testDataKey)
        {
            T response = requestFunc();
            string responseText = ToJson(response);

            UpdateTestData(testDataKey, responseText);
        }

        public void AddResponse<T>(Func<T> requestFunc, string testDataKey, TestDataType type)
        {
            T response = requestFunc();
            string responseText = ToJson(response);

            AddTestData(testDataKey, responseText, type);
        }

        public void AddTestData(string key, string value, TestDataType type)
        {
            if (key == null)
            {
                throw new ArgumentNullException(nameof(key));
            }

            string testCaseName = TestContext.CurrentContext.Test.MethodName;
            if (string.IsNullOrWhiteSpace(testCaseName))
            {
                throw new InvalidOperationException("Test case cannot be null or empty.");
            }

            var settings = new JsonSerializerSettings { DateParseHandling = DateParseHandling.None };

            switch (type)
            {
                case TestDataType.TestSpecific:
                    // Check Environment/TestClassName.json
                    if (_testData != null)
                    {
                        if (!_testData.ContainsKey(testCaseName))
                        {
                            _testData.Add(testCaseName, string.Empty);
                        }

                        string testCaseText = _testData?[testCaseName].ToString();

                        Dictionary<string, dynamic> testCaseData =
                            JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(testCaseText, settings)
                            ?? new Dictionary<string, dynamic>();

                        testCaseData.Add(key, JsonConvert.DeserializeObject<dynamic>(value));

                        // Save to file
                        _testData[testCaseName] = testCaseData;

                        string testDataText = ToJson(_testData);

                        string filePath = Path.Combine(SolutionEnvironmentDirectory, GetClassName() + ".json");

                        File.WriteAllText(filePath, testDataText);
                    }
                    break;
                case TestDataType.EnvGlobals:
                    // Check Environment/Globals.json
                    if (_globalTestData != null)
                    {
                        // Save to file
                        _globalTestData.Add(key, JsonConvert.DeserializeObject<dynamic>(value));

                        string globalTestDataText = ToJson(_globalTestData);

                        string filePath = Path.Combine(SolutionEnvironmentDirectory, "Globals.json");

                        File.WriteAllText(filePath, globalTestDataText);
                    }
                    break;
                case TestDataType.Shared:
                    // Check Shared/TestClassName.json
                    if (_sharedTestData != null)
                    {
                        if (!_sharedTestData.ContainsKey(testCaseName))
                        {
                            _sharedTestData.Add(testCaseName, string.Empty);
                        }

                        string testCaseText = _sharedTestData?[testCaseName].ToString();

                        Dictionary<string, dynamic> testCaseData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(testCaseText, settings)
                                                                   ?? new Dictionary<string, dynamic>();

                        testCaseData.Add(key, JsonConvert.DeserializeObject<dynamic>(value));

                        // Save to file
                        _sharedTestData[testCaseName] = testCaseData;

                        string sharedTestDataText = ToJson(_sharedTestData);

                        string filePath = Path.Combine(SolutionSharedEnvironmentDirectory, GetClassName() + ".json");

                        File.WriteAllText(filePath, sharedTestDataText);
                    }
                    break;
                default:
                    throw new ArgumentOutOfRangeException(nameof(type), type, null);
            }
        }

        #endregion

        private void LoadTestData()
        {
            var settings = new JsonSerializerSettings { DateParseHandling = DateParseHandling.None };

            string filePath = Path.Combine(EnvironmentDirectory, GetClassName() + ".json");

            if (File.Exists(filePath))
            {
                string testDataText = File.ReadAllText(filePath);
                _testData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(testDataText, settings);
            }

            filePath = Path.Combine(EnvironmentDirectory, "Globals.json");
            if (File.Exists(filePath))
            {
                string globalTestDataText = File.ReadAllText(filePath);
                _globalTestData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(globalTestDataText, settings);

            }

            filePath = Path.Combine(SharedEnvironmentDirectory, GetClassName() + ".json");
            if (File.Exists(filePath))
            {
                string sharedTestDataText = File.ReadAllText(filePath);
                _sharedTestData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(sharedTestDataText, settings);
            }

            filePath = Path.Combine(TestDataDirectory, "ApprovedSiteServiceKeys.json");
            if (!File.Exists(filePath))
            {
                throw new InvalidOperationException($"Did not find required file '{filePath}'");
            }
            else
            {
                string approvedSiteSvcKeysText = File.ReadAllText(filePath);
                _approvedSiteServiceKeys = JsonConvert.DeserializeObject<List<string>>(approvedSiteSvcKeysText, settings);
            }
        }

        private void UpdateTestData(string key, string value)
        {
            if (key == null)
            {
                throw new ArgumentNullException(nameof(key));
            }

            var settings = new JsonSerializerSettings { DateParseHandling = DateParseHandling.None };

            string testCaseName = TestContext.CurrentContext.Test.MethodName;
            if (string.IsNullOrWhiteSpace(testCaseName))
            {
                throw new InvalidOperationException("Test case cannot be null or empty.");
            }

            // Check Environment/TestClassName.json
            if (_testData != null && _testData.ContainsKey(testCaseName))
            {
                string testCaseText = _testData?[testCaseName].ToString();

                Dictionary<string, dynamic> testCaseData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(testCaseText, settings)
                                                           ?? new Dictionary<string, dynamic>();

                if (testCaseData.ContainsKey(key))
                {
                    testCaseData[key] = JsonConvert.DeserializeObject<dynamic>(value);
                }
                else
                {
                    throw new InvalidOperationException($"Key: {key} was not found in test case: {testCaseName}");
                }

                // Save to file
                _testData[testCaseName] = testCaseData;

                string testDataText = ToJson(_testData);

                string filePath = Path.Combine(SolutionEnvironmentDirectory, GetClassName() + ".json");

                File.WriteAllText(filePath, testDataText);
                return;
            }

            // Check Environment/Globals.json
            if (_globalTestData != null && _globalTestData.ContainsKey(key))
            {
                // Save to file
                _globalTestData[key] = JsonConvert.DeserializeObject<dynamic>(value);

                string globalTestDataText = ToJson(_globalTestData);

                string filePath = Path.Combine(SolutionEnvironmentDirectory, "Globals.json");

                File.WriteAllText(filePath, globalTestDataText);
                return;
            }

            // Check Shared/TestClassName.json
            if (_sharedTestData != null && _sharedTestData.ContainsKey(testCaseName))
            {
                string testCaseText = _sharedTestData?[testCaseName].ToString();

                Dictionary<string, dynamic> testCaseData = JsonConvert.DeserializeObject<Dictionary<string, dynamic>>(testCaseText, settings)
                                                           ?? new Dictionary<string, dynamic>();

                if (testCaseData.ContainsKey(key))
                {
                    testCaseData[key] = JsonConvert.DeserializeObject<dynamic>(value);
                }
                else
                {
                    throw new InvalidOperationException($"Key: {key} was not found in test case: {testCaseName}");
                }

                // Save to file
                _sharedTestData[testCaseName] = testCaseData;

                string sharedTestDataText = ToJson(_sharedTestData);

                string filePath = Path.Combine(SolutionSharedEnvironmentDirectory, GetClassName() + ".json");

                File.WriteAllText(filePath, sharedTestDataText);
                return;
            }

            throw new InvalidOperationException("Test data file or key was not found.");
        }

        private static string ReplaceMacros(string text, IDictionary<string, string> macros)
        {
            if (macros is null || text is null)
            {
                return text;
            }

            return macros.Aggregate(text, (current, macro) => current.Replace('<' + macro.Key + '>', macro.Value));
        }

        private static string GetClassName()
        {
            string className = TestContext.CurrentContext.Test.ClassName;
            if (string.IsNullOrEmpty(className))
            {
                throw new InvalidOperationException(nameof(className) + " cannot be null or empty.");
            }

            return className.Split('.').Last();
        }
    }

    public enum TestDataType
    {
        TestSpecific,
        EnvGlobals,
        Shared
    }
```

## **XML Deserialization**

Either decorate your root entity with the XmlRoot attribute which will be used at compile time, or decorate the class itself.

```C#
[Serializable, XmlRoot(Namespace = "www.contoso.com", ElementName = "MyGroupName", DataType = "string", IsNullable=true)]
```

Or specify the root attribute when de serializing at runtime.

```C#
XmlRootAttribute xRoot = new XmlRootAttribute();
xRoot.ElementName = "user";
// xRoot.Namespace = "http://www.cpandl.com";
xRoot.IsNullable = true;

XmlSerializer xs = new XmlSerializer(typeof(User),xRoot);
```

Example:
```C#
public static T ReadXml<T>(
    string xmlFile,
    string rootElementName,
    Func<string, string> prepareData = null)
{
    if (string.IsNullOrWhiteSpace(xmlFile))
    {
        throw new ArgumentNullException(nameof(xmlFile));
    }

    string filePath = TestFilePath.GetAbsolutePath(xmlFile);
    string xml = File.ReadAllText(filePath);

    if (prepareData != null)
    {
        xml = prepareData(xml);
        File.WriteAllText(filePath, xml);
    }

    var xRoot = new XmlRootAttribute();
    xRoot.ElementName = rootElementName;
    var reader = new XmlSerializer(typeof(T), xRoot);
    var streamReader = new StreamReader(filePath);

    using (streamReader)
    {
        var data = (T)reader.Deserialize(streamReader);
        return data;
    }
}
```

## **[XDocument](https://learn.microsoft.com/en-us/dotnet/api/system.xml.linq.xdocument?view=net-6.0)**

Represents an XML document.

Example:

```C#
private static IEnumerable<string> GetConfigsObjectFactoryNames(
    string fileName,
    string elementName = "dataSource",
    string attributeName = "objectFactoryName"
)
{
    string installsCapabilitiesFilePath = BuildPath.Configs(fileName);
    var installsCapabilities = XDocument.Load(installsCapabilitiesFilePath);

    IEnumerable<XElement> elements = installsCapabilities.Descendants(elementName);

    return elements.Attributes(attributeName).Select(a => a.Value);
}
```



# 3. **File I/O**

Reference: https://docs.microsoft.com/en-gb/dotnet/csharp/programming-guide/file-system/

## **Get File Path**

- Ensure that the file is copied to output directory (VS studio file properties) first
- `appPath` below will return `C:\Devwork\stash\ecwapptgen\CreateApptsUtility.Tests\bin\Debug\net6.0\` in a `Debug` build for example

```C#
namespace ConsoleApp
{
    class Program
    {
        static void Main(string[] args)
        {
            var appPath = AppDomain.CurrentDomain.BaseDirectory;
            var path = Path.Combine(
                appPath,
                @"Testfiles\TextFile1.txt");

            if (File.Exists(path))
            {
                Console.WriteLine("Exists");
            }
            else
            {
                Console.WriteLine("Does not exist");
            }
        }
    }
}
```

# 4. **LINQ Utility**

## Using a `Select` and `Where` LINQ

The following retrieves a list of descriptions from the reactions, and then creates a list of attribute objects based on each description object using the second `select` clause

```C#
var list.AddRange(resource?.ReactionR4?.Select(r => r?.Description).Where(s => !string.IsNullOrEmpty(s))
  .Distinct()
  .Select(description =>
    new Attribute {
      Category = CategoryTypeName,
        Description = description
    }).ToList() ??
  new List<Attribute>());
```

## Using [Select.Many()](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.selectmany?view=net-7.0)

```C#
//set up some data for our example
var tuple1 = new { Name = "Tuple1", Values = new int [] { 1, 2, 3 } };
var tuple2 = new { Name = "Tuple2", Values = new int [] { 4, 5, 6 } };
var tuple3 = new { Name = "Tuple3", Values = new int [] { 7, 8, 9 } };

//put the tuples into a collection
var tuples = new [] { tuple1, tuple2, tuple3 };

//"tupleValues" is an IEnumerable<IEnumerable<int>> that contains { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } }
var tupleValues = tuples.Select(t => t.Values);

//"tupleSelectManyValues" is an IEnumerable<int> that contains { 1, 2, 3, 4, 5, 6, 7, 8, 9 }
var tupleSelectManyValues = tuples.SelectMany(t => t.Values)
```




# TODO

- Notes on JArrayExtensions for newtonsoft library

```C#
    public static class JArrayTools
    {
        public static bool TryGetJObject(this JArray jArray, string key, string value, out JObject outJObject)
        {
            outJObject = default;
            foreach (JToken jToken in jArray)
            {
                var jObject = (JObject)jToken;
                if (jObject.TryGetValue(key.ToLowerInvariant(), out JToken tokenValue))
                {
                    var tkValue = tokenValue.Value<string>()?.ToLowerInvariant();
                    if (string.IsNullOrEmpty(tkValue) || !tkValue.Equals(value.ToLowerInvariant()))
                    {
                        continue;
                    }
                    outJObject = jObject;
                    return true;
                }
            }
            return false;
        }
    }
}
```

- Add notes on TestFile helpers that we use in testing. These methods are invaluable, especially the use of the `Func` delegate parameter to prepare the json data
