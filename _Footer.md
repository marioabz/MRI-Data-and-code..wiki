>> help(pydicom.dataset)


Help on module pydicom.dataset in pydicom:

NAME
    pydicom.dataset - Module for Dataset class

DESCRIPTION
    Overview of Dicom object model:
    
    Dataset(derived class of Python's dict class)
       contains DataElement instances (DataElement is a class with tag, VR, value)
         the value can be a Sequence instance
            (Sequence is derived from Python's list),
         or just a regular value like a number, string, etc.,
         or a list of regular values, e.g. a 3d coordinate
                Sequence's are a list of Datasets (note recursive nature here)

CLASSES
    builtins.Exception(builtins.BaseException)
        PropertyError
    builtins.dict(builtins.object)
        Dataset
            FileDataset
    
    class Dataset(builtins.dict)
     |  A collection (dictionary) of Dicom `DataElement` instances.
     |  
     |  Example of two ways to retrieve or set values:
     |  
     |  1. dataset[0x10, 0x10].value --> patient's name
     |  2. dataset.PatientName --> patient's name
     |  
     |  Example (2) uses DICOM "keywords", defined starting in 2011 standard.
     |  PatientName is not actually a member of the object, but unknown member
     |  requests are checked against the DICOM dictionary. If the name matches a
     |  DicomDictionary descriptive string, the corresponding tag is used
     |  to look up or set the `DataElement` instance's value.
     |  
     |  :attribute indent_chars: for string display, the characters used to indent
     |     nested Data Elements (e.g. sequence items). Default is three spaces.
     |  
     |  Method resolution order:
     |      Dataset
     |      builtins.dict
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __contains__(self, name)
     |      Extend dict.__contains__() to handle DICOM keywords.
     |      
     |      This is called for code like: ``if 'SliceLocation' in dataset``.
     |  
     |  __delattr__(self, name)
     |      Intercept requests to delete an attribute by name, e.g. del ds.name
     |      
     |      If name is a DICOM keyword, then delete the corresponding tag
     |         and data_element. Else, delete an instance (python) attribute
     |         as any other class would do
     |  
     |  __delitem__(self, key)
     |      Intercept requests to delete an attribute by key, e.g. del ds[tag]
     |  
     |  __dir__(self)
     |      Give a list of attributes available in the dataset
     |      
     |      List of attributes is used, for example, in auto-completion in editors
     |         or command-line environments.
     |  
     |  __enter__(self)
     |  
     |  __eq__(self, other)
     |      Compare `self` and `other` for equality
     |      
     |      Returns
     |      -------
     |      bool
     |          The result if `self` and `other` are the same class
     |      NotImplemented
     |          If `other` is not the same class as `self` then returning
     |          NotImplemented delegates the result to superclass.__eq__(subclass)
     |  
     |  __exit__(self, exc_type, exc_val, exc_tb)
     |  
     |  __getattr__(self, name)
     |      Intercept requests for unknown Dataset python-attribute names.
     |      
     |      If the name matches a Dicom keyword,
     |      return the value for the data_element with the corresponding tag.
     |  
     |  __getitem__(self, key)
     |      Operator for dataset[key] request.
     |  
     |  __init__(self, *args, **kwargs)
     |  
     |  __iter__(self)
     |      Method to iterate through the dataset, returning data_elements.
     |      e.g.:
     |      for data_element in dataset:
     |          do_something...
     |      The data_elements are returned in DICOM order,
     |      i.e. in increasing order by tag value.
     |      Sequence items are returned as a single data_element; it is up to the
     |         calling code to recurse into the Sequence items if desired
     |  
     |  __ne__(self, other)
     |      Compare `self` and `other` for inequality
     |  
     |  __repr__ = __str__(self)
     |  
     |  __setattr__(self, name, value)
     |      Intercept any attempts to set a value for an instance attribute.
     |      
     |      If name is a dicom descriptive string (cleaned with CleanName),
     |      then set the corresponding tag and data_element.
     |      Else, set an instance (python) attribute as any other class would do.
     |  
     |  __setitem__(self, key, value)
     |      Operator for dataset[key]=value. Check consistency, and deal with private tags
     |  
     |  __str__(self)
     |      Handle str(dataset).
     |  
     |  add(self, data_element)
     |      Equivalent to dataset[data_element.tag] = data_element.
     |  
     |  add_new(self, tag, VR, value)
     |      Create a new DataElement instance and add it to this Dataset.
     |  
     |  data_element(self, name)
     |      Return the full data_element instance for the given descriptive name.
     |      
     |      Parameters
     |      ----------
     |      name: str
     |          A DICOM keyword
     |      
     |      Returns
     |      -------
     |      DataElement instance or None
     |          Returns a DataElement instance in this dataset with the given name.
     |          If the tag for that name is not found, returns None.
     |  
     |  decode(self)
     |      Apply character set decoding to all data elements.
     |      
     |      See DICOM PS3.5-2008 6.1.1.
     |  
     |  dir(self, *filters)
     |      Return an alphabetical list of data_element keywords in the dataset.
     |      
     |      Intended mainly for use in interactive Python sessions.
     |      
     |      Parameters
     |      ----------
     |      filters : str
     |          Zero or more string arguments to the function. Used for
     |          case-insensitive match to any part of the DICOM name.
     |      
     |      Returns
     |      -------
     |      All data_element names in this dataset matching the filters.
     |      If no filters, return all DICOM keywords in the dataset.
     |  
     |  formatted_lines(self, element_format='%(tag)s %(name)-35.35s %(VR)s: %(repval)s', sequence_element_format='%(tag)s %(name)-35.35s %(VR)s: %(repval)s', indent_format=None)
     |      A generator to give back a formatted string representing each line
     |      one at a time. Example:
     |          for line in dataset.formatted_lines("%(name)s=%(repval)s", "SQ:%(name)s=%(repval)s"):
     |              print(line)
     |      See the source code for default values which illustrate some of the names that can be used in the
     |      format strings
     |      indent_format -- not used in current version. Placeholder for future functionality.
     |  
     |  get(self, key, default=None)
     |      Extend dict.get() to handle DICOM keywords
     |  
     |  get_item(self, key)
     |      Return the raw data element if possible.
     |      It will be raw if the user has never accessed the value,
     |      or set their own value.
     |      Note if the data element is a deferred-read element,
     |      then it is read and converted before being returned
     |  
     |  group_dataset(self, group)
     |      Return a Dataset containing only data_elements of a certain group.
     |      
     |      Parameters
     |      ----------
     |      group : the group part of a dicom (group, element) tag.
     |      
     |      Returns
     |      -------
     |      A dataset instance containing data elements of the group specified.
     |  
     |  iterall(self)
     |      Iterate through the dataset, yielding all data elements.
     |      
     |      Unlike Dataset.__iter__, this *does* recurse into sequences,
     |      and so returns all data elements as if the file were "flattened".
     |  
     |  remove_private_tags(self)
     |      Remove all Dicom private tags in this dataset and those contained within.
     |  
     |  save_as(self, filename, write_like_original=True)
     |      Write the dataset to a file.
     |      
     |      Parameters
     |      ----------
     |      filename : str
     |          Name of file to save new DICOM file to.
     |      write_like_original : boolean
     |          If True (default), preserves the following information from
     |          the dataset:
     |          -preamble -- if no preamble in read file, than not used here
     |          -hasFileMeta -- if writer did not do file meta information,
     |              then don't write here either
     |          -seq.is_undefined_length -- if original had delimiters, write them now too,
     |              instead of the more sensible length characters
     |          - is_undefined_length_sequence_item -- for datasets that belong to a
     |              sequence, write the undefined length delimiters if that is
     |              what the original had.
     |          If False, produces a "nicer" DICOM file for other readers,
     |              where all lengths are explicit.
     |      
     |      See Also
     |      --------
     |      pydicom.filewriter.write_file
     |          Write a DICOM file from a FileDataset instance.
     |      
     |      Notes
     |      -----
     |      Set dataset.preamble if you want something other than 128 0-bytes.
     |      If the dataset was read from an existing dicom file, then its preamble
     |      was stored at read time. It is up to the user to ensure the preamble is still
     |      correct for its purposes.
     |      
     |      If there is no Transfer Syntax tag in the dataset, then set
     |      dataset.is_implicit_VR and dataset.is_little_endian
     |      to determine the transfer syntax used to write the file.
     |  
     |  top(self)
     |      Show the DICOM tags, but only the top level; do not recurse into Sequences
     |  
     |  trait_names(self)
     |      Return a list of valid names for auto-completion code
     |      Used in IPython, so that data element names can be found
     |      and offered for autocompletion on the IPython command line
     |  
     |  update(self, dictionary)
     |      Extend dict.update() to handle DICOM keywords.
     |  
     |  walk(self, callback, recursive=True)
     |      Walk over given function for all dataset data_elements.
     |      
     |      Visit all data_elements, possibly recursing into sequences and their datasets,
     |      The callback function is called for each data_element
     |      (including SQ element).
     |      Can be used to perform an operation on certain types of data_elements.
     |      E.g., `remove_private_tags`() finds all private tags and deletes them.
     |      `DataElement`s will come back in DICOM order (by increasing tag number
     |      within their dataset)
     |      
     |      Parameters
     |      ----------
     |      callback: a callable that takes two arguments: a dataset, and
     |                a data_element belonging to that dataset.
     |      recursive : boolean
     |          Flag to indicate whether to recurse into Sequences
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  pixel_array
     |      Return the pixel data as a NumPy array
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  __hash__ = None
     |  
     |  default_element_format = '%(tag)s %(name)-35.35s %(VR)s: %(repval)s'
     |  
     |  default_sequence_element_format = '%(tag)s %(name)-35.35s %(VR)s: %(re...
     |  
     |  indent_chars = '   '
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.dict:
     |  
     |  __ge__(self, value, /)
     |      Return self>=value.
     |  
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |  
     |  __gt__(self, value, /)
     |      Return self>value.
     |  
     |  __le__(self, value, /)
     |      Return self<=value.
     |  
     |  __len__(self, /)
     |      Return len(self).
     |  
     |  __lt__(self, value, /)
     |      Return self<value.
     |  
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |  
     |  __sizeof__(...)
     |      D.__sizeof__() -> size of D in memory, in bytes
     |  
     |  clear(...)
     |      D.clear() -> None.  Remove all items from D.
     |  
     |  copy(...)
     |      D.copy() -> a shallow copy of D
     |  
     |  fromkeys(iterable, value=None, /) from builtins.type
     |      Returns a new dict with keys from iterable and values equal to value.
     |  
     |  items(...)
     |      D.items() -> a set-like object providing a view on D's items
     |  
     |  keys(...)
     |      D.keys() -> a set-like object providing a view on D's keys
     |  
     |  pop(...)
     |      D.pop(k[,d]) -> v, remove specified key and return the corresponding value.
     |      If key is not found, d is returned if given, otherwise KeyError is raised
     |  
     |  popitem(...)
     |      D.popitem() -> (k, v), remove and return some (key, value) pair as a
     |      2-tuple; but raise KeyError if D is empty.
     |  
     |  setdefault(...)
     |      D.setdefault(k[,d]) -> D.get(k,d), also set D[k]=d if k not in D
     |  
     |  values(...)
     |      D.values() -> an object providing a view on D's values
    
    class FileDataset(Dataset)
     |  Method resolution order:
     |      FileDataset
     |      Dataset
     |      builtins.dict
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, filename_or_obj, dataset, preamble=None, file_meta=None, is_implicit_VR=True, is_little_endian=True)
     |      Initialize a dataset read from a DICOM file.
     |      
     |      Parameters
     |      ----------
     |      filename_or_obj : str, None
     |          Full path and filename to the file. Use None if is a BytesIO.
     |      dataset : Dataset, dict
     |          Some form of dictionary, usually a Dataset from read_dataset()
     |      preamble : None, optional
     |          The 128-byte DICOM preamble
     |      file_meta : None, optional
     |          The file meta info dataset, as returned by _read_file_meta,
     |          or an empty dataset if no file meta information is in the file.
     |      is_implicit_VR : boolean, optional
     |          True (default) if implicit VR transfer syntax used; False if explicit VR.
     |      is_little_endian : boolean
     |          True (default) if little-endian transfer syntax used; False if big-endian.
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Dataset:
     |  
     |  __contains__(self, name)
     |      Extend dict.__contains__() to handle DICOM keywords.
     |      
     |      This is called for code like: ``if 'SliceLocation' in dataset``.
     |  
     |  __delattr__(self, name)
     |      Intercept requests to delete an attribute by name, e.g. del ds.name
     |      
     |      If name is a DICOM keyword, then delete the corresponding tag
     |         and data_element. Else, delete an instance (python) attribute
     |         as any other class would do
     |  
     |  __delitem__(self, key)
     |      Intercept requests to delete an attribute by key, e.g. del ds[tag]
     |  
     |  __dir__(self)
     |      Give a list of attributes available in the dataset
     |      
     |      List of attributes is used, for example, in auto-completion in editors
     |         or command-line environments.
     |  
     |  __enter__(self)
     |  
     |  __eq__(self, other)
     |      Compare `self` and `other` for equality
     |      
     |      Returns
     |      -------
     |      bool
     |          The result if `self` and `other` are the same class
     |      NotImplemented
     |          If `other` is not the same class as `self` then returning
     |          NotImplemented delegates the result to superclass.__eq__(subclass)
     |  
     |  __exit__(self, exc_type, exc_val, exc_tb)
     |  
     |  __getattr__(self, name)
     |      Intercept requests for unknown Dataset python-attribute names.
     |      
     |      If the name matches a Dicom keyword,
     |      return the value for the data_element with the corresponding tag.
     |  
     |  __getitem__(self, key)
     |      Operator for dataset[key] request.
     |  
     |  __iter__(self)
     |      Method to iterate through the dataset, returning data_elements.
     |      e.g.:
     |      for data_element in dataset:
     |          do_something...
     |      The data_elements are returned in DICOM order,
     |      i.e. in increasing order by tag value.
     |      Sequence items are returned as a single data_element; it is up to the
     |         calling code to recurse into the Sequence items if desired
     |  
     |  __ne__(self, other)
     |      Compare `self` and `other` for inequality
     |  
     |  __repr__ = __str__(self)
     |      Handle str(dataset).
     |  
     |  __setattr__(self, name, value)
     |      Intercept any attempts to set a value for an instance attribute.
     |      
     |      If name is a dicom descriptive string (cleaned with CleanName),
     |      then set the corresponding tag and data_element.
     |      Else, set an instance (python) attribute as any other class would do.
     |  
     |  __setitem__(self, key, value)
     |      Operator for dataset[key]=value. Check consistency, and deal with private tags
     |  
     |  __str__(self)
     |      Handle str(dataset).
     |  
     |  add(self, data_element)
     |      Equivalent to dataset[data_element.tag] = data_element.
     |  
     |  add_new(self, tag, VR, value)
     |      Create a new DataElement instance and add it to this Dataset.
     |  
     |  data_element(self, name)
     |      Return the full data_element instance for the given descriptive name.
     |      
     |      Parameters
     |      ----------
     |      name: str
     |          A DICOM keyword
     |      
     |      Returns
     |      -------
     |      DataElement instance or None
     |          Returns a DataElement instance in this dataset with the given name.
     |          If the tag for that name is not found, returns None.
     |  
     |  decode(self)
     |      Apply character set decoding to all data elements.
     |      
     |      See DICOM PS3.5-2008 6.1.1.
     |  
     |  dir(self, *filters)
     |      Return an alphabetical list of data_element keywords in the dataset.
     |      
     |      Intended mainly for use in interactive Python sessions.
     |      
     |      Parameters
     |      ----------
     |      filters : str
     |          Zero or more string arguments to the function. Used for
     |          case-insensitive match to any part of the DICOM name.
     |      
     |      Returns
     |      -------
     |      All data_element names in this dataset matching the filters.
     |      If no filters, return all DICOM keywords in the dataset.
     |  
     |  formatted_lines(self, element_format='%(tag)s %(name)-35.35s %(VR)s: %(repval)s', sequence_element_format='%(tag)s %(name)-35.35s %(VR)s: %(repval)s', indent_format=None)
     |      A generator to give back a formatted string representing each line
     |      one at a time. Example:
     |          for line in dataset.formatted_lines("%(name)s=%(repval)s", "SQ:%(name)s=%(repval)s"):
     |              print(line)
     |      See the source code for default values which illustrate some of the names that can be used in the
     |      format strings
     |      indent_format -- not used in current version. Placeholder for future functionality.
     |  
     |  get(self, key, default=None)
     |      Extend dict.get() to handle DICOM keywords
     |  
     |  get_item(self, key)
     |      Return the raw data element if possible.
     |      It will be raw if the user has never accessed the value,
     |      or set their own value.
     |      Note if the data element is a deferred-read element,
     |      then it is read and converted before being returned
     |  
     |  group_dataset(self, group)
     |      Return a Dataset containing only data_elements of a certain group.
     |      
     |      Parameters
     |      ----------
     |      group : the group part of a dicom (group, element) tag.
     |      
     |      Returns
     |      -------
     |      A dataset instance containing data elements of the group specified.
     |  
     |  iterall(self)
     |      Iterate through the dataset, yielding all data elements.
     |      
     |      Unlike Dataset.__iter__, this *does* recurse into sequences,
     |      and so returns all data elements as if the file were "flattened".
     |  
     |  remove_private_tags(self)
     |      Remove all Dicom private tags in this dataset and those contained within.
     |  
     |  save_as(self, filename, write_like_original=True)
     |      Write the dataset to a file.
     |      
     |      Parameters
     |      ----------
     |      filename : str
     |          Name of file to save new DICOM file to.
     |      write_like_original : boolean
     |          If True (default), preserves the following information from
     |          the dataset:
     |          -preamble -- if no preamble in read file, than not used here
     |          -hasFileMeta -- if writer did not do file meta information,
     |              then don't write here either
     |          -seq.is_undefined_length -- if original had delimiters, write them now too,
     |              instead of the more sensible length characters
     |          - is_undefined_length_sequence_item -- for datasets that belong to a
     |              sequence, write the undefined length delimiters if that is
     |              what the original had.
     |          If False, produces a "nicer" DICOM file for other readers,
     |              where all lengths are explicit.
     |      
     |      See Also
     |      --------
     |      pydicom.filewriter.write_file
     |          Write a DICOM file from a FileDataset instance.
     |      
     |      Notes
     |      -----
     |      Set dataset.preamble if you want something other than 128 0-bytes.
     |      If the dataset was read from an existing dicom file, then its preamble
     |      was stored at read time. It is up to the user to ensure the preamble is still
     |      correct for its purposes.
     |      
     |      If there is no Transfer Syntax tag in the dataset, then set
     |      dataset.is_implicit_VR and dataset.is_little_endian
     |      to determine the transfer syntax used to write the file.
     |  
     |  top(self)
     |      Show the DICOM tags, but only the top level; do not recurse into Sequences
     |  
     |  trait_names(self)
     |      Return a list of valid names for auto-completion code
     |      Used in IPython, so that data element names can be found
     |      and offered for autocompletion on the IPython command line
     |  
     |  update(self, dictionary)
     |      Extend dict.update() to handle DICOM keywords.
     |  
     |  walk(self, callback, recursive=True)
     |      Walk over given function for all dataset data_elements.
     |      
     |      Visit all data_elements, possibly recursing into sequences and their datasets,
     |      The callback function is called for each data_element
     |      (including SQ element).
     |      Can be used to perform an operation on certain types of data_elements.
     |      E.g., `remove_private_tags`() finds all private tags and deletes them.
     |      `DataElement`s will come back in DICOM order (by increasing tag number
     |      within their dataset)
     |      
     |      Parameters
     |      ----------
     |      callback: a callable that takes two arguments: a dataset, and
     |                a data_element belonging to that dataset.
     |      recursive : boolean
     |          Flag to indicate whether to recurse into Sequences
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Dataset:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  pixel_array
     |      Return the pixel data as a NumPy array
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes inherited from Dataset:
     |  
     |  __hash__ = None
     |  
     |  default_element_format = '%(tag)s %(name)-35.35s %(VR)s: %(repval)s'
     |  
     |  default_sequence_element_format = '%(tag)s %(name)-35.35s %(VR)s: %(re...
     |  
     |  indent_chars = '   '
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.dict:
     |  
     |  __ge__(self, value, /)
     |      Return self>=value.
     |  
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |  
     |  __gt__(self, value, /)
     |      Return self>value.
     |  
     |  __le__(self, value, /)
     |      Return self<=value.
     |  
     |  __len__(self, /)
     |      Return len(self).
     |  
     |  __lt__(self, value, /)
     |      Return self<value.
     |  
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |  
     |  __sizeof__(...)
     |      D.__sizeof__() -> size of D in memory, in bytes
     |  
     |  clear(...)
     |      D.clear() -> None.  Remove all items from D.
     |  
     |  copy(...)
     |      D.copy() -> a shallow copy of D
     |  
     |  fromkeys(iterable, value=None, /) from builtins.type
     |      Returns a new dict with keys from iterable and values equal to value.
     |  
     |  items(...)
     |      D.items() -> a set-like object providing a view on D's items
     |  
     |  keys(...)
     |      D.keys() -> a set-like object providing a view on D's keys
     |  
     |  pop(...)
     |      D.pop(k[,d]) -> v, remove specified key and return the corresponding value.
     |      If key is not found, d is returned if given, otherwise KeyError is raised
     |  
     |  popitem(...)
     |      D.popitem() -> (k, v), remove and return some (key, value) pair as a
     |      2-tuple; but raise KeyError if D is empty.
     |  
     |  setdefault(...)
     |      D.setdefault(k[,d]) -> D.get(k,d), also set D[k]=d if k not in D
     |  
     |  values(...)
     |      D.values() -> an object providing a view on D's values
    
    class PropertyError(builtins.Exception)
     |  For AttributeErrors caught in a property, so do not go to __getattr__
     |  
     |  Method resolution order:
     |      PropertyError
     |      builtins.Exception
     |      builtins.BaseException
     |      builtins.object
     |  
     |  Data descriptors defined here:
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.Exception:
     |  
     |  __init__(self, /, *args, **kwargs)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.BaseException:
     |  
     |  __delattr__(self, name, /)
     |      Implement delattr(self, name).
     |  
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |  
     |  __reduce__(...)
     |  
     |  __repr__(self, /)
     |      Return repr(self).
     |  
     |  __setattr__(self, name, value, /)
     |      Implement setattr(self, name, value).
     |  
     |  __setstate__(...)
     |  
     |  __str__(self, /)
     |      Return str(self).
     |  
     |  with_traceback(...)
     |      Exception.with_traceback(tb) --
     |      set self.__traceback__ to tb and return self.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from builtins.BaseException:
     |  
     |  __cause__
     |      exception cause
     |  
     |  __context__
     |      exception context
     |  
     |  __dict__
     |  
     |  __suppress_context__
     |  
     |  __traceback__
     |  
     |  args

FUNCTIONS
    stat(path, *, dir_fd=None, follow_symlinks=True)
        Perform a stat system call on the given path.
        
          path
            Path to be examined; can be string, bytes, or open-file-descriptor int.
          dir_fd
            If not None, it should be a file descriptor open to a directory,
            and path should be a relative string; path will then be relative to
            that directory.
          follow_symlinks
            If False, and the last element of the path is a symbolic link,
            stat will examine the symbolic link itself instead of the file
            the link points to.
        
        dir_fd and follow_symlinks may not be implemented
          on your platform.  If they are unavailable, using them will raise a
          NotImplementedError.
        
        It's an error to use dir_fd or follow_symlinks when specifying path as
          an open file descriptor.

DATA
    NotCompressedPixelTransferSyntaxes = ['1.2.840.10008.1.2.1', '1.2.840....
    UncompressedPixelTransferSyntaxes = ['1.2.840.10008.1.2.1', '1.2.840.1...
    default_encoding = 'iso8859'
    have_gdcm = False
    have_jpeg_ls = False
    have_numpy = True
    have_pillow = True
    logger = <logging.Logger object>
    stat_available = True
    sys_is_little_endian = True

FILE
    c:\python34\lib\site-packages\pydicom-1.0.0a1-py3.4.egg\pydicom\dataset.py