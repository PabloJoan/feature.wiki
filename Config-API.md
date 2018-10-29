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
    'name_of_third_feature'  => $feature_array
];

$config_array = [
    'features' => $features_array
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
    'description' => 'this is a description'
];

$features_array = [
    'name_of_first_feature' => $feature_array
];

$config_array = [
    'features' => $features_array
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
            'variant2' => 0
        ]
    ]
];

$config_array = [
    'features' => $features_array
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
            ]
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 0,
                'variant3' => 100
            ],
            'users' => [
                'variant1' => 'user_1',
                'variant2' => ['user_2', 'user_3']
            ]
        ]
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
            ]
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 0,
                'variant3' => 100
            ],
            'groups' => [
                'variant1' => 'group_1',
                'variant2' => ['group_2', 'group_3']
            ]
        ]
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
            ]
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
            ]
        ]
    ],
    'source' => 'source_2'
]);
$feature->variant('feature1'); // ''
$feature->variant('feature2'); // 'variant2'
```
***
## $config_array['features']['feature_name']['admin']
***
The `$feature_array['admin']` is string that should name a variant that should be shown for all admin users. For single-variant features this name will almost always be `'on'`.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'enabled' => 0,
            'admin' => 'on'
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 100
            ],
            'admin' => 'variant1'
        ]
    ],
    'user' => [
        'is-admin' => true
    ]
]);
$feature->variant('feature1'); // 'on'
$feature->variant('feature2'); // 'variant1'
```
***
## $config_array['features']['feature_name']['internal']
***
The `$feature_array['internal']` is string that should name a variant that should be shown for all internal requests. For single-variant features this name will almost always be `'on'`.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'enabled' => 0,
            'internal' => 'on'
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 100
            ],
            'internal' => 'variant1'
        ]
    ],
    'user' => [
        'internal-ip' => true
    ]
]);
$feature->variant('feature1'); // 'on'
$feature->variant('feature2'); // 'variant1'
```
***
## $config_array['features']['feature_name']['public_url_override']
***
The `$feature_array['public_url_override']` is a boolean value that allows all requests, to turn on a feature and choose a variant via the `features` query param. If `'public_url_override'` is true and the request contains a `features` query param that specifies a variant for the feature in question, that variant is used. The value of the `features` param is a comma-delimited list of features where each feature is either simply the name of the feature, indicating the feature should be enabled with variant `'on'` or the name of a feature, a colon, and the variant name. E.g. a request with `features=foo,bar:x,baz:off` would turn on feature `foo`, turn on feature `bar` with variant `x`, and turn off feature `baz`.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'enabled' => 0,
            'public_url_override' => true
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 100
            ],
            'public_url_override' => true
        ]
    ],
    'url' => 'http://www.testurl.com/?feature=feature1:on,feature2:variant1'
]);
$feature->variant('feature1'); // 'on'
$feature->variant('feature2'); // 'variant1'
```
***
## $config_array['features']['feature_name']['bucketing']
***
The `$feature_array['bucketing']` is a string that specifies how users are bucketed when a feature is enabled for only a percentage of users. The default value, `'random'`, causes each request to be bucketed independently meaning that the same user will be in different buckets on different requests. This is typically used for features that should have no user-visible effects but where we want to ramp up something like the switch from master to shards or a new version of jquery.

The bucketing value `'user'`, causes bucketing to be based on the signed-in user id.

Finally the bucketing value, `'uaid'`, causes bucketing via the UAID cookie or Session Id which means a user will be in the same bucket regardless of whether they are signed in or not.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'bucketing' => 'random'
        ],
        'feature2' => [
            'bucketing' => 'user'
        ],
        'feature3' => [
            'bucketing' => 'uaid'
        ]
    ]
]);
```
***
## $config_array['features']['feature_name']['exclude_from']
***
The `$feature_array['exclude_from']` is an associative array with 3 properties, `'zips'`, `'regions'`, `'countries'`. Each of them being an array of strings that would turn off a feature to the specified user that has either the following zip-code, region or country.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'enabled' => 100,
            'excluded_from' => ['zips' => ['10001']]
        ],
        'feature2' => [
            'enabled' => 100,
            'excluded_from' => ['regions' => ['new york']]
        ],
        'feature3' => [
            'enabled' => 100,
            'excluded_from' => ['zips' => ['countries']]
        ]
    ],
    'user' => [
        'zipcode' => '10001',
        'region' => 'new york',
        'country' => 'us',
    ]
]);

$feature->isEnabled('feature1'); // false
$feature->isEnabled('feature2'); // false
$feature->isEnabled('feature3'); // false
```
***
## $config_array['features']['feature_name']['start']
***
The `$feature_array['start']` is a supported date or time formatted string according to php.net. [http://php.net/manual/en/datetime.formats.php](http://php.net/manual/en/datetime.formats.php). The `$feature_array['start']` value defines when the feature starts to become enabled.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'enabled' => 100,
            'start' => 'tomorrow'
        ],
        'feature2' => [
            'enabled' => 100,
            'start' => 'today'
        ]
    ]
]);

$feature->isEnabled('feature1'); // false
$feature->isEnabled('feature2'); // true
```
***
## $config_array['features']['feature_name']['end']
***
The `$feature_array['end']` is a supported date or time formatted string according to php.net. [http://php.net/manual/en/datetime.formats.php](http://php.net/manual/en/datetime.formats.php). The `$feature_array['end']` value defines when the feature expires and is no longer enabled.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'enabled' => 100,
            'end' => 'tomorrow'
        ],
        'feature2' => [
            'enabled' => 100,
            'end' => 'today'
        ]
    ]
]);

$feature->isEnabled('feature1'); // true
$feature->isEnabled('feature2'); // false
```

***
# $config_array['user']
***
The `$config_array['user']` is a user array that is used to calculate variants.
```php
$feature = new Feature([
    'user' => [
        'uaid' => 'the UAID of the user. Could be a cookie, session_id, etc.',
        'id' => 'the ID of a user registered in a database. Could be user_name.',
        'group' => 'a group the user is a part of.',
        'zipcode' => 'the zipcode the user is from, or the zipcode of the request.',
        'region' => 'the region the user is from, or the region of the request.',
        'country' => 'the country the user is from, or the country of the request.'
        'is-admin' => false, // boolean value answering "is this an admin user?"
        'internal-ip' => false // boolean value answering "is the request internal?"
    ]
]);
```

***
# $config_array['url']
***
The `$config_array['url']` is a valid URL string according to [http://www.faqs.org/rfcs/rfc2396](http://www.faqs.org/rfcs/rfc2396). This url is used to calculate variants for features that have `'public_url_override'` set to `true`. The value of the `features` param is a comma-delimited list of features where each feature is either simply the name of the feature, indicating the feature should be enabled with variant `'on'` or the name of a feature, a colon, and the variant name. E.g. a request with `features=foo,bar:x,baz:off` would turn on feature `foo`, turn on feature `bar` with variant `x`, and turn off feature `baz`.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'enabled' => 0,
            'public_url_override' => true
        ],
        'feature2' => [
            'enabled' => [
                'variant1' => 0,
                'variant2' => 100
            ],
            'public_url_override' => true
        ]
    ],
    'url' => 'http://www.testurl.com/?feature=feature1:on,feature2:variant1'
]);
$feature->variant('feature1'); // 'on'
$feature->variant('feature2'); // 'variant1'
```

***
# $config_array['source']
***
The `$config_array['source']` is any string that categorizes the source of origin or entry. This is the source value that is used to calculate variants for features that have the `'sources'` array configured.
```php
$feature = new Feature([
    'features' => [
        'feature1' => [
            'sources' => [
                'on' => 'source_1',
                'off' => ['source_2', 'source_3']
            ]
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
            ]
        ]
    ],
    'source' => 'source_2'
]);
$feature->variant('feature1'); // ''
$feature->variant('feature2'); // 'variant2'
```
