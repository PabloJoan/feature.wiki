This documents the Configuration Array needed to construct the [The Feature Class](https://github.com/PabloJoan/feature/wiki/The-Feature-Class). None of the parameters are required to construct the array.
```php
use PabloJoan\Feature\Feature;

$config_array = [
    'features' => [ /* the $config_array['features'] array. */ ],
    'user'     => [ /* the $config_array['user'] array. */ ],
    'url'      => 'a valid URL string according to http://www.faqs.org/rfcs/rfc2396',
    'source'   => 'any string that categorizes the source of origin or entry.'
];

$feature = new Feature( $config_array );
```
***
# $config_array['features']
***
The `$features_array` is an associative array of multiple $feature_array where the keys of they array is the name for the feature.
```php
$features_array = [
    'name_of_first_feature'  => $feature_array,
    'name_of_second_feature' => $feature_array,
    'name_of_third_feature'  => $feature_array,
];

$config_array = [
    'features' => $features_array,
];

$feature = new Feature( $config_array );

// the $features_array can also be used to change
// your features config at runtime
$feature->changeFeatures($features_array);
```
***
## $config_array['features']['feature_name']['description']
***
The `$feature_array['description']` is a string describing the specified feature.
```php
$feature_array = [
    'description' => 'this is a description';
];

$features_array = [
    'name_of_first_feature' => $feature_array
];

$config_array = [
    'features' => $features_array,
];

$feature = new Feature( $config_array );
echo $feature->description('name_of_first_feature');
// 'this is a description'
```
***
## $config_array['features']['feature_name']['enabled']
***
The value of `$feature_array['enabled']` is an associative array whose keys are names of variants and whose values are the percentage of requests that should see each variant.

As a shorthand to support the common case of a feature with only one variant, `'$feature_array['enabled']` can also be specified as a percentage from 0 to 100.
```php
$features_array = [
    'name_of_first_feature' => [
        'enabled' => 50
    ],
    'name_of_second_feature' => [
        'enabled' => [
            'variant1' => 100,
            'variant2' => 0,
        ]
    ],
];

$config_array = [
    'features' => $features_array,
];

$feature = new Feature( $config_array );

$feature->isEnabled('name_of_first_feature');
// %50 true and %50 false
$feature->variant('name_of_first_feature');
// %50 'on' and %50 ''

$feature->isEnabled('name_of_second_feature');
// %100 true and %0 false
$feature->variant('name_of_second_feature');
// %100 'variant1' and %0 'variant2'
```
***
## $config_array['features']['feature_name']['users']
***
The `$feature_array['users']` is an associative array variants provide a mapping from variant names to lists of users. In the fully specified case, the value will be an array whose keys are the names of variants and whose values are lists of user names or ids, as appropriate. As a shorthand, if the list of user names is a single element it can be specified with just the name or id.
```php
    $config_array['features']['feature_name'] = ['users' => ['on' => 'fred']];
```
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'users' => [
                'on' => 'user_1',
                'off' => ['user_2', 'user_3']
            ],
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 0,
                'variant3' => 100,
            ],
            'users' => [
                'variant1' => 'user_1',
                'variant2' => ['user_2', 'user_3']
            ],
        ],
    ],
    'user' => [
        'id' => 'user_2'
    ]
]);
$feature->variant('feature1'); // ''
$feature->variant('feature2'); // 'variant2'

$feature->variantFor('feature1', ['id' => 'user_1']); // 'on'
$feature->variantFor('feature1', ['id' => 'user_3']); // ''

$feature->variantFor('feature2', ['id' => 'user_1']); // 'variant1'
$feature->variantFor('feature2', ['id' => 'user_3']); // 'variant2'
```
***
## $config_array['features']['feature_name']['groups']
***
The `$feature_array['groups']` is an associative array variants provide a mapping from variant names to lists of groups. In the fully specified case, the value will be an array whose keys are the names of variants and whose values are lists of group names or ids, as appropriate. As a shorthand, if the list of group ids is a single element it can be specified with just the name or id.
```php
    $config_array['features']['feature_name'] = ['groups' => ['on' => 'group1']];
```
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'groups' => [
                'on' => 'group_1',
                'off' => ['group_2', 'group_3']
            ],
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 0,
                'variant3' => 100,
            ],
            'groups' => [
                'variant1' => 'group_1',
                'variant2' => ['group_2', 'group_3']
            ],
        ],
    ],
    'user' => [
        'group' => 'group_2'
    ]
]);
$feature->variant('feature1'); // ''
$feature->variant('feature2'); // 'variant2'

$feature->variantFor('feature1', ['group' => 'user_1']); // 'on'
$feature->variantFor('feature1', ['group' => 'user_3']); // ''

$feature->variantFor('feature2', ['group' => 'user_1']); // 'variant1'
$feature->variantFor('feature2', ['group' => 'user_3']); // 'variant2'
```
***
## $config_array['features']['feature_name']['sources']
***
The `$feature_array['sources']` is an associative array variants provide a mapping from variant names to lists of sources. In the fully specified case, the value will be an array whose keys are the names of variants and whose values are lists of sources, as appropriate. As a shorthand, if the list of sources is a single element it can be specified with just the source name.
```php
    $config_array['features']['feature_name'] = ['sources' => ['on' => 'source1']];
```
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'sources' => [
                'on' => 'source_1',
                'off' => ['source_2', 'source_3']
            ],
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 0,
                'variant3' => 100,
            ],
            'sources' => [
                'variant1' => 'source_1',
                'variant2' => ['source_2', 'source_3']
            ],
        ],
    ],
    'source' => 'source_2'
]);
$feature->variant('feature1'); // ''
$feature->variant('feature2'); // 'variant2'
```